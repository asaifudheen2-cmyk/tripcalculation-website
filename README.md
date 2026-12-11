<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Trip Kanakku</title>
<style>
  /* 1. Page muzhuvan */
  body {
    font-family: Arial, sans-serif;
    margin: 0 auto;
    max-width: 420px;
    padding: 16px;
    min-height: 100vh;
    color: white;
    background: linear-gradient(#4a0612, #0b0204 380px) #0b0204;
  }

  /* 2. Mukalile valiya total */
  .top { text-align: center; }
  .top small { color: #b99; }
  #total { font-size: 52px; font-weight: bold; margin: 4px 0 10px; }

  /* 3. Cards */
  .card {
    background: #170a0d;
    border: 1px solid #3a1a21;
    border-radius: 20px;
    padding: 14px;
    margin-top: 14px;
    animation: varuka 0.5s ease;
  }
  @keyframes varuka {
    from { opacity: 0; transform: translateY(25px); }
  }

  /* 4. Type cheyyunna boxukal */
  label { display: block; font-size: 13px; color: #b99; margin-top: 8px; }
  input {
    width: 100%;
    box-sizing: border-box;
    padding: 12px;
    margin-top: 4px;
    font-size: 17px;
    color: white;
    background: #0b0204;
    border: 1px solid #3a1a21;
    border-radius: 12px;
    outline: none;
  }
  input:focus { border-color: #ff4d67; }

  /* 5. Buttons */
  button { color: white; border: none; cursor: pointer; font-size: 14px; background: none; }
  button:active { transform: scale(0.92); }
  .row { display: flex; gap: 8px; align-items: center; }
  .row > * { flex: 1; }
  .tabs { background: #0b0204; border-radius: 14px; padding: 4px; margin-top: 8px; }
  .tabs button { padding: 11px 2px; border-radius: 11px; }
  .tabs button.on { background: #ff4d67; box-shadow: 0 0 14px #ff4d6788; }
  .people button {
    flex: 0 0 36px;
    height: 36px;
    border-radius: 50%;
    background: #3a1a21;
    font-size: 20px;
  }

  /* 6. Vattathilulla icons */
  .icons button b {
    display: block;
    width: 58px;
    height: 58px;
    line-height: 58px;
    margin: 0 auto 6px;
    font-size: 28px;
    border-radius: 50%;
    background: #2a1a1e;
    transition: 0.25s;
  }
  .icons button.on b { background: #ff4d67; box-shadow: 0 0 18px #ff4d67; transform: translateY(-4px); }
  .icons span { display: block; color: #ff8a9b; font-size: 12px; margin-top: 3px; }

  /* 7. Add button, list */
  .add { width: 100%; padding: 12px; margin-top: 10px; border-radius: 12px; background: #ff4d67; font-weight: bold; }
  .add.minus { background: #3a1a21; }
  .line button { color: #ff8a9b; margin-left: 8px; }

  .hide { display: none; }
  .big { font-size: 30px; font-weight: bold; }
  .line { display: flex; justify-content: space-between; padding: 6px 0; }
</style>
</head>
<body>

<div class="top">
  <h3>Trip Cost</h3>
  <small>Trip total</small>
  <div id="total">₹0</div>
  <div class="card row people">
    <button onclick="changePeople(-1)">−</button>
    <div>👥 <span id="persons">2</span> per · <span id="each">₹0</span> each</div>
    <button onclick="changePeople(1)">+</button>
  </div>
</div>

<div class="card">
  <label>💰 Oral ethra rupa thannu?</label>
  <input type="number" id="given" placeholder="eg: 5000">
  <div class="line"><span id="balanceText">Bakki</span><b id="balance">₹0</b></div>
</div>

<div class="card">
  <div class="row icons">
    <button id="foodBtn" onclick="openBox('food')"><b>🍛</b>Food<span id="foodShow">₹0</span></button>
    <button id="waterBtn" onclick="openBox('water')"><b>💧</b>Water<span id="waterShow">₹0</span></button>
    <button id="stayBtn" onclick="openBox('stay')"><b>🛏️</b>Stay<span id="stayShow">₹0</span></button>
    <button id="otherBtn" onclick="openBox('other')"><b>🎒</b>Other<span id="otherShow">₹0</span></button>
  </div>

  <div id="addBox" class="hide">
    <label>Enthinu?</label><input type="text" id="note" placeholder="eg: Lunch">
    <label id="amountLabel">Ethra rupa?</label><input type="number" id="amount">
    <div id="stayBox" class="row hide">
      <div><label>Ethra room?</label><input type="number" id="rooms" value="1"></div>
      <div><label>Ethra rathri?</label><input type="number" id="nights" value="1"></div>
    </div>
    <div class="row">
      <button class="add" onclick="addItem(1)">+ Add</button>
      <button class="add minus" onclick="addItem(-1)">− Minus</button>
    </div>
  </div>
  <div id="list"></div>
</div>

<div class="card">
  <div class="row tabs" id="modeTabs">
    <button class="on" onclick="pick(this, 'own')">🚗 Own</button>
    <button onclick="pick(this, 'rent')">🚙 Rent</button>
    <button onclick="pick(this, 'bus')">🚌 Bus</button>
    <button onclick="pick(this, 'train')">🚆 Train</button>
  </div>

  <div id="carBox">
    <div class="row tabs" id="fuelTabs">
      <button class="on" onclick="pick(this, 'Petrol')">Petrol</button>
      <button onclick="pick(this, 'Diesel')">Diesel</button>
    </div>
    <label>Distance, one side (km)</label><input type="number" id="km">
    <div class="row">
      <div><label>Mileage (km/L)</label><input type="number" id="mileage"></div>
      <div><label id="priceLabel">Petrol vila (₹/L)</label><input type="number" id="price"></div>
    </div>
  </div>

  <div id="rentBox" class="hide">
    <div class="row">
      <div><label>Rent / divasam</label><input type="number" id="rent"></div>
      <div><label>Ethra divasam?</label><input type="number" id="days" value="1"></div>
    </div>
  </div>

  <div id="ticketBox" class="hide">
    <label>Oralude ticket, one side (₹)</label><input type="number" id="ticket">
    <div class="row">
      <button class="add" onclick="addTicket(1)">+ Add</button>
      <button class="add minus" onclick="addTicket(-1)">− Minus</button>
    </div>
  </div>

  <div class="row tabs" id="tripTabs">
    <button onclick="pick(this, 1)">One way</button>
    <button class="on" onclick="pick(this, 2)">Round trip ×2</button>
  </div>
</div>

<div class="card">
  <label id="travelLabel">Fuel chelav</label>
  <div class="big" id="travel">₹0</div>
  <div id="detail"></div>
</div>

<script>
  // user thiranjeduthath ivide ormichu vekkunnu
  let persons = 2;
  const chosen = { modeTabs: "own", fuelTabs: "Petrol", tripTabs: 2 };

  // add cheytha chelavukal ellam ee list-il
  const items = [];
  let current = "food";
  const icons = { food: "🍛", water: "💧", stay: "🛏️", other: "🎒", bus: "🚌", train: "🚆" };

  const boxes = ["food", "water", "stay", "other"];

  // id koduth element edukkan
  function el(id) { return document.getElementById(id); }
  // box-ile number edukkan
  function num(id) { return Number(el(id).value); }
  // number-ine ₹17,500 pole aakkan
  function rs(n) { return (n < 0 ? "− " : "") + "₹" + Math.abs(Math.round(n)).toLocaleString("en-IN"); }
  function hide(id, yes) { el(id).classList.toggle("hide", yes); }

  function changePeople(step) {
    persons = Math.max(1, persons + step);
    calculate();
  }

  // click cheytha button mathram chuvappakkum
  function pick(button, value) {
    const group = button.parentElement;
    for (const b of group.children) b.classList.remove("on");
    button.classList.add("on");
    chosen[group.id] = value;
    calculate();
  }

  // click cheytha icon-inte box thurakkum
  function openBox(name) {
    current = name;
    for (const n of boxes) {
      el(n + "Btn").classList.toggle("on", n === name);
    }
    hide("addBox", false);
    hide("stayBox", name !== "stay");
    el("amountLabel").textContent = name === "stay" ? "Oru room, oru rathri (₹)" : "Ethra rupa?";
    el("amount").focus();
  }

  // sign = 1 aanenkil koottum, -1 aanenkil kurakkum
  function addItem(sign) {
    let amount = num("amount");
    if (current === "stay") amount = amount * num("rooms") * num("nights");
    save(current, el("note").value || current, amount, sign);
    el("note").value = "";
    el("amount").value = "";
  }

  function addTicket(sign) {
    const times = chosen.tripTabs;
    const amount = num("ticket") * times * persons;
    const note = chosen.modeTabs + " (" + persons + " per × " + times + ")";
    save(chosen.modeTabs, note, amount, sign);
    el("ticket").value = "";
    calculate();
  }

  function save(type, note, amount, sign) {
    if (amount <= 0) return;
    if (sign === -1 && amount > sum(type)) {
      alert("Ullathinekkal kooduthal minus cheyyan pattilla");
      return;
    }
    items.push({ type: type, note: note, amount: amount * sign });
    calculate();
  }

  function removeItem(index) {
    items.splice(index, 1);
    calculate();
  }

  // oru type-ile ellam koottum
  function sum(type) {
    let t = 0;
    for (const item of items) {
      if (item.type === type) t += item.amount;
    }
    return t;
  }

  function showList() {
    el("list").innerHTML = "";
    items.forEach(function (item, index) {
      const row = document.createElement("div");
      row.className = "line";

      const text = document.createElement("span");
      text.textContent = icons[item.type] + " " + item.note;

      const right = document.createElement("span");
      right.textContent = rs(item.amount);

      const del = document.createElement("button");
      del.textContent = "✕";
      del.onclick = function () { removeItem(index); };

      right.appendChild(del);
      row.append(text, right);
      el("list").appendChild(row);
    });
  }

  function calculate() {
    const mode = chosen.modeTabs;
    const times = chosen.tripTabs;
    const isCar = mode === "own" || mode === "rent";

    hide("carBox", !isCar);
    hide("rentBox", mode !== "rent");
    hide("ticketBox", isCar);
    el("priceLabel").textContent = chosen.fuelTabs + " vila (₹/L)";

    // yathra chelav
    let travel = 0;
    let rent = 0;
    let detail = "";
    if (isCar) {
      const km = num("km") * times;
      const litres = num("mileage") > 0 ? km / num("mileage") : 0;
      travel = litres * num("price");
      detail = km + " km · " + litres.toFixed(1) + " L " + chosen.fuelTabs;
      if (mode === "rent") {
        rent = num("rent") * num("days");
        detail += " · Rent " + rs(rent);
      }
      el("travelLabel").textContent = "Fuel chelav";
    } else {
      travel = sum("bus") + sum("train");
      detail = "Add cheytha ella ticket-um";
      el("travelLabel").textContent = "Ticket chelav";
    }

    // car aanenkil munp add cheytha ticket-um koottanam
    const tickets = isCar ? sum("bus") + sum("train") : 0;
    const total = travel + rent + tickets + sum("food") + sum("water") + sum("stay") + sum("other");
    const balance = num("given") * persons - total;

    el("persons").textContent = persons;
    el("total").textContent = rs(total);
    el("each").textContent = rs(total / persons);
    el("travel").textContent = rs(travel);
    el("detail").textContent = detail;
    for (const n of boxes) {
      el(n + "Show").textContent = rs(sum(n));
    }
    showList();
    el("balanceText").textContent = balance < 0 ? "❗ Kuravu" : "✅ Bakki";
    el("balance").textContent = rs(Math.abs(balance));
  }

  document.addEventListener("input", calculate);
  calculate();
</script>
</body>
</html>
