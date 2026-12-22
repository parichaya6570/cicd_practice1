
<template>
  <main>
    <div class="container">
      <h1>🌿 ที่เที่ยวในจังหวัดน่าน</h1>

      <p class="author">
        จัดทำโดย นางสาวปริชญา เรื้อตื้อ
      </p>

      <p class="subtitle">
        สัมผัสธรรมชาติและวัฒนธรรมเมืองน่าน
      </p>

      <div class="places">
        <div class="card">
          <h2>🏯 วัดภูมินทร์</h2>
          <p>ชมภาพจิตรกรรมฝาผนังปู่ม่านย่าม่าน
          และสถาปัตยกรรมอันงดงาม</p>
        </div>

        <div class="card">
          <h2>🌄 ดอยเสมอดาว</h2>
          <p>ชมทะเลหมอก พระอาทิตย์ขึ้น
          และท้องฟ้าที่เต็มไปด้วยดวงดาว</p>
        </div>

        <div class="card">
          <h2>🧂 บ่อเกลือ</h2>
          <p>สัมผัสวิถีชีวิตชุมชน
          และการทำเกลือภูเขาแบบดั้งเดิม</p>
        </div>
      </div>

      <footer>
        <p>Nan Province | เมืองน่าน เมืองแห่งธรรมชาติ</p>
      </footer>
    </div>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Tahoma", sans-serif;
  background: #edf1e6;
}

main {
  min-height: 100vh;
  padding: 40px 20px;
}

.container {
  max-width: 900px;
  margin: auto;
  background: #fffdf5;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  color: #526b53;
  font-size: 32px;   
}

.author {
  text-align: center;
  color: #777;
}

.subtitle {
  text-align: center;
  color: #a18b69;
  margin: 25px 0;
}

.places {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}

.card {
  flex: 1 1 220px;
  background: #e5eddf;
  padding: 25px;
  border-radius: 15px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 18px rgba(82, 107, 83, 0.2);
}

.card h2 {
  color: #526b53;
  font-size: 21px;
}

.card p {
  color: #555;
  line-height: 1.8;
}

footer {
  text-align: center;
  margin-top: 35px;
  color: #88927e;
  font-size: 14px;
}
</style>
