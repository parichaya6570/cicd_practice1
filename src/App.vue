<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>

<template>
  <main class="container">
    <header>
      <h1>เที่ยวเมืองน่าน</h1>
      <p>แนะนำสถานที่ท่องเที่ยวในจังหวัดน่าน</p>
      <p class="author">จัดทำโดย นางสาวปริชญา เรื้อตื้อ</p>
    </header>

    <section class="content">
      <h2>สถานที่ท่องเที่ยวแนะนำ</h2>

      <ul>
        <li>🏯 วัดภูมินทร์</li>
        <li>🌄 ดอยเสมอดาว</li>
        <li>🏔️ บ่อเกลือ</li>
      </ul>

      <PlaceCard />
    </section>

    <footer>
      <p>เสน่ห์เมืองน่าน เมืองแห่งธรรมชาติและวัฒนธรรม</p>
    </footer>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #edf3ef;
  color: #344b40;
}

.container {
  max-width: 900px;
  margin: 40px auto;
  padding: 20px;
}

header {
  text-align: center;
  background: linear-gradient(135deg, #789889, #b9d2c4);
  color: white;
  padding: 50px 20px;
  border-radius: 20px;
  box-shadow: 0 5px 15px #00000015;
}

header h1 {
  font-size: 40px;
  margin-bottom: 10px;
}

header p {
  font-size: 18px;
}

.author {
  font-size: 14px;
  opacity: 0.9;
}

.content {
  background: white;
  margin-top: 25px;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 5px 15px #00000010;
}

.content h2 {
  color: #557765;
  border-bottom: 2px solid #d5e5da;
  padding-bottom: 10px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  background: #f0f6f1;
  margin: 12px 0;
  padding: 18px;
  border-radius: 12px;
  font-size: 18px;
  transition: 0.3s;
}

li:hover {
  background: #d8e9dc;
  transform: translateX(5px);
}

footer {
  text-align: center;
  margin-top: 25px;
  color: #789889;
  font-size: 14px;
}
</style>