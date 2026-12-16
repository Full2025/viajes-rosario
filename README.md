[server.js](https://github.com/user-attachments/files/36442538/server.js)
const express = require("express");
const path = require("path");
const PORT = process.env.PORT || 3000;
const app = express();
app.use(express.json({ limit: "1mb" }));
app.use(express.static(path.join(__dirname, "public")));

const rides = new Map(), drivers = new Set(), watchers = new Map();
const base = () => process.env.BASE_URL || process.env.RENDER_EXTERNAL_URL || "http://localhost:" + PORT;
const send = (res, o) => res.write("data: " + JSON.stringify(o) + "\n\n");
const pub = (id, o) => (watchers.get(id) || new Set()).forEach(r => send(r, o));
const fareFor = km => Math.round((2500 + km * 950) / 50) * 50;        

app.get("/api/stream", (req, res) => {
  res.set({ "Content-Type": "text/event-stream", "Cache-Control": "no-cache", Connection: "keep-alive" });
  res.flushHeaders();
  const hb = setInterval(() => res.write(": ping\n\n"), 25000);
  let set;
  if (req.query.role === "driver") {
    drivers.add(res); set = drivers;
    [...rides.values()].filter(r => r.status === "requested").forEach(r => send(res, { t: "ride", ride: r }));
  } else {
    const id = String(req.query.ride);
    if (!watchers.has(id)) watchers.set(id, new Set());      
    set = watchers.get(id); set.add(res);
    const r = rides.get(id);      
    if (r) send(res, { status: r.status, pos: r.pos, paid: r.paid });
  }
  req.on("close", () => { clearInterval(hb); set.delete(res); });
});

app.post("/api/rides", (req, res) => {
  const b = req.body;
  if (!b || !b.from || !b.to || !Array.isArray(b.geom)) return res.status(400).json({ error: "Datos incompletos" });
  const km = Math.min(100, Math.max(0.5, Number(b.km) || 1));
  const r = {
    id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
    from: b.from, to: b.to, geom: b.geom, km, min: Number(b.min) || 5,
    fare: fareFor(km), status: "requested", paid: false
  };
  rides.set(r.id, r);
  drivers.forEach(d => send(d, { t: "ride", ride: r }));
  res.json(r);
});

app.get("/api/rides/:id", (req, res) => {
  const r = rides.get(req.params.id);
  if (!r) return res.status(404).json({ error: "Viaje no encontrado" });
  res.json({ id: r.id, status: r.status, paid: r.paid, fare: r.fare, km: r.km, from: r.from, to: r.to });
});

app.post("/api/rides/:id/accept", (req, res) => {
  const r = rides.get(req.params.id);
  if (!r || r.status !== "requested") return res.status(409).json({ error: "El pedido ya no está disponible" });
  r.status = "accepted";
  pub(r.id, { status: r.status });
  drivers.forEach(d => send(d, { t: "taken", id: r.id }));
  res.json({ ok: true });
});

app.post("/api/rides/:id/pos", (req, res) => {
  const r = rides.get(req.params.id), b = req.body || {};
  if (!r || r.status === "cancelled") return res.status(404).json({ error: "Viaje no encontrado" });
  if (["accepted", "arrived", "ride", "done"].includes(b.status)) r.status = b.status;
  if (Array.isArray(b.pos)) r.pos = b.pos;
  pub(r.id, { status: r.status, pos: r.pos });
  res.json({ ok: true });
});

app.post("/api/rides/:id/cancel", (req, res) => {
  const r = rides.get(req.params.id);
  if (!r || r.status === "done") return res.status(400).json({ error: "No se puede cancelar" });
  r.status = "cancelled";
  pub(r.id, { status: r.status });
  drivers.forEach(d => send(d, { t: "cancel", id: r.id }));
  res.json({ ok: true });
});

app.post("/api/rides/:id/cash", (req, res) => {
  const r = rides.get(req.params.id);
  if (!r || r.status !== "done") return res.status(400).json({ error: "El viaje no terminó" });
  r.paid = "cash";
  pub(r.id, { status: r.status, paid: r.paid });
  res.json({ ok: true });
});

app.post("/api/rides/:id/pay", async (req, res) => {
  const r = rides.get(req.params.id);
  if (!r || r.status !== "done") return res.status(400).json({ error: "El viaje no terminó" });
  const token = process.env.MP_ACCESS_TOKEN;
  if (!token) return res.status(503).json({ error: "Falta configurar Mercado Pago" });
  try {
    const url = base() + "/?ride=" + r.id;
    const q = await fetch("https://api.mercadopago.com/checkout/preferences", {
      method: "POST",
      headers: { Authorization: "Bearer " + token, "Content-Type": "application/json" },
      body: JSON.stringify({
        items: [{ title: "Viaje " + r.from.lb + " a " + r.to.lb, quantity: 1, unit_price: r.fare, currency_id: "ARS" }],
        external_reference: r.id,
        back_urls: { success: url, failure: url, pending: url },
        auto_return: "approved",
        notification_url: base() + "/api/mp/webhook"
      })
    });
    const j = await q.json();
    const link = token.startsWith("TEST-") ? j.sandbox_init_point || j.init_point : j.init_point;
    if (!link) throw new Error(JSON.stringify(j));
    res.json({ url: link });
  } catch (e) {
    console.error(e);
    res.status(502).json({ error: "No pudimos iniciar el pago" });
  }
});

app.post("/api/mp/webhook", async (req, res) => {
  res.sendStatus(200);
  try {
    const id = (req.body && req.body.data && req.body.data.id) || req.query["data.id"] || req.query.id;
    if (!id || !process.env.MP_ACCESS_TOKEN) return;
    const p = await (await fetch("https://api.mercadopago.com/v1/payments/" + id, {
      headers: { Authorization: "Bearer " + process.env.MP_ACCESS_TOKEN }
    })).json();
    const r = rides.get(p.external_reference);
    if (r && p.status === "approved" && p.transaction_amount >= r.fare) {
      r.paid = "mercadopago";
      pub(r.id, { status: r.status, paid: r.paid });
    }
  } catch (e) { console.error(e); }
});

app.listen(PORT, () => console.log("Viajes Rosario en puerto " + PORT));
