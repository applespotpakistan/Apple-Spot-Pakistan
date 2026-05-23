<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Apple Spot Pakistan</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:'Poppins',sans-serif;
    }body{
  background:#0d0d0d;
  color:white;
}

.header{
  background:black;
  padding:20px;
  text-align:center;
  border-bottom:2px solid #d4af37;
}

.header h1{
  color:#d4af37;
  font-size:34px;
}

.header p{
  margin-top:5px;
  color:#ccc;
}

.container{
  width:90%;
  max-width:700px;
  margin:30px auto;
  background:white;
  color:black;
  border-radius:20px;
  padding:25px;
  box-shadow:0 0 25px rgba(0,0,0,0.4);
}

.section-title{
  font-size:24px;
  margin-bottom:20px;
  font-weight:700;
}

.input-group{
  margin-bottom:18px;
}

.input-group label{
  display:block;
  margin-bottom:7px;
  font-weight:600;
}

.input-group input,
.input-group select,
.input-group textarea{
  width:100%;
  padding:14px;
  border-radius:12px;
  border:1px solid #ccc;
  font-size:15px;
}

.plans{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:15px;
  margin-top:10px;
}

.plan{
  border:2px solid #ddd;
  border-radius:15px;
  padding:15px;
  cursor:pointer;
  transition:0.3s;
}

.plan:hover{
  border-color:#d4af37;
  transform:translateY(-3px);
}

.plan h3{
  margin-bottom:5px;
}

.iphone-list{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:15px;
  margin-top:10px;
}

.iphone-card{
  border:1px solid #ddd;
  border-radius:15px;
  padding:15px;
  text-align:center;
}

.iphone-card img{
  width:100%;
  max-height:180px;
  object-fit:contain;
}

.submit-btn{
  width:100%;
  padding:16px;
  border:none;
  border-radius:14px;
  background:#000;
  color:#fff;
  font-size:18px;
  font-weight:600;
  margin-top:25px;
  cursor:pointer;
  transition:0.3s;
}

.submit-btn:hover{
  background:#d4af37;
  color:black;
}

.footer{
  text-align:center;
  padding:20px;
  color:#999;
}

@media(max-width:700px){
  .plans,
  .iphone-list{
    grid-template-columns:1fr;
  }
}

  </style>
</head>
<body>  <div class="header">
    <h1>APPLE SPOT PAKISTAN</h1>
    <p>Installment Order Form</p>
  </div>  <div class="container"><div class="section-title">Order Your iPhone</div>

<form>

  <div class="input-group">
    <label>Full Name</label>
    <input type="text" placeholder="Enter your full name">
  </div>

  <div class="input-group">
    <label>Phone Number</label>
    <input type="tel" placeholder="03XXXXXXXXX">
  </div>

  <div class="input-group">
    <label>WhatsApp Number</label>
    <input type="tel" placeholder="03XXXXXXXXX">
  </div>

  <div class="input-group">
    <label>CNIC Number</label>
    <input type="text" placeholder="XXXXX-XXXXXXX-X">
  </div>

  <div class="input-group">
    <label>Full Address</label>
    <textarea rows="4" placeholder="Enter complete address"></textarea>
  </div>

  <div class="input-group">
    <label>Select iPhone</label>

    <div class="iphone-list">

      <div class="iphone-card">
        <img src="https://images.unsplash.com/photo-1695048133142-1a20484d2569?q=80&w=1000" alt="iPhone">
        <h3>iPhone 15 Pro Max</h3>
        <p>PKR 519,999</p>
      </div>

      <div class="iphone-card">
        <img src="https://images.unsplash.com/photo-1592750475338-74b7b21085ab?q=80&w=1000" alt="iPhone">
        <h3>iPhone 15 Pro</h3>
        <p>PKR 459,999</p>
      </div>

    </div>
  </div>

  <div class="input-group">
    <label>Select Installment Plan</label>

    <div class="plans">

      <div class="plan">
        <h3>3 Months</h3>
        <p>0% Markup</p>
      </div>

      <div class="plan">
        <h3>6 Months</h3>
        <p>5% Markup</p>
      </div>

      <div class="plan">
        <h3>12 Months</h3>
        <p>10% Markup</p>
      </div>

      <div class="plan">
        <h3>18 Months</h3>
        <p>15% Markup</p>
      </div>

    </div>
  </div>

  <div class="input-group">
    <label>Upload CNIC Front</label>
    <input type="file">
  </div>

  <div class="input-group">
    <label>Upload CNIC Back</label>
    <input type="file">
  </div>

  <div class="input-group">
    <label>Upload Selfie with CNIC</label>
    <input type="file">
  </div>

  <button class="submit-btn">Submit Order</button>

</form>

  </div>  <div class="footer">
    © 2026 Apple Spot Pakistan — All Rights Reserved
  </div></body>
</html>
