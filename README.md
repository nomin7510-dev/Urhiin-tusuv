<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <title>Өрхийн төсөв</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f8;
            display: flex;
            justify-content: center;
            margin-top: 50px;
        }
        .container {
            background: white;
            padding: 20px;
            width: 350px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h2 {
            text-align: center;
        }
        input, select, button {
            width: 100%;
            padding: 8px;
            margin: 5px 0;
        }
        button {
            background: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
            border-radius: 5px;
        }
        .summary {
            margin-top: 15px;
        }
        .summary p {
            margin: 5px 0;
            font-weight: bold;
        }
        ul {
            padding-left: 20px;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Өрхийн төсөв</h2>

    <input type="text" id="desc" placeholder="Тайлбар">
    <input type="number" id="amount" placeholder="Дүн (₮)">
    
    <select id="type">
        <option value="income">Орлого</option>
        <option value="expense">Зарлага</option>
    </select>

    <button onclick="addTransaction()">Нэмэх</button>

    <div class="summary">
        <p>Нийт орлого: <span id="income">0</span> ₮</p>
        <p>Нийт зарлага: <span id="expense">0</span> ₮</p>
        <p>Үлдэгдэл: <span id="balance">0</span> ₮</p>
    </div>

    <h4>Жагсаалт</h4>
    <ul id="list"></ul>
</div>

<script>
    let totalIncome = 0;
    let totalExpense = 0;

    function addTransaction() {
        const desc = document.getElementById("desc").value;
        const amount = Number(document.getElementById("amount").value);
        const type = document.getElementById("type").value;

        if (desc === "" || amount <= 0) {
            alert("Мэдээллээ зөв оруулна уу!");
            return;
        }

        const list = document.getElementById("list");
        const li = document.createElement("li");

        if (type === "income") {
            totalIncome += amount;
            li.textContent = `➕ ${desc}: ${amount} ₮`;
        } else {
            totalExpense += amount;
            li.textContent = `➖ ${desc}: ${amount} ₮`;
        }

        list.appendChild(li);

        document.getElementById("income").textContent = totalIncome;
        document.getElementById("expense").textContent = totalExpense;
        document.getElementById("balance").textContent = totalIncome - totalExpense;

        document.getElementById("desc").value = "";
        document.getElementById("amount").value = "";
    }
</script>

</body>
</html>
