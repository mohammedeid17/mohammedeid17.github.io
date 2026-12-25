---
layout: home
title: Happy Birthday Ya Khoukha 🎂
list_title: أهم حدث في حياتي اليوم
---

<style>
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
  }

  .bday-hero {
    background: linear-gradient(135deg, #ff758c 0%, #ff7eb3 100%);
    color: white;
    padding: 40px 25px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 12px 30px rgba(255, 117, 140, 0.35);
    margin-bottom: 35px;
    animation: fadeIn 1s ease-out;
  }

  .bday-hero h1 {
    font-size: 2.3em;
    margin-bottom: 10px;
    color: #fff;
    border: none;
  }

  .bday-arabic {
    font-size: 1.5em;
    font-weight: bold;
    margin: 15px 0;
    direction: rtl;
    color: #fff8f9;
  }

  .bday-message {
    font-size: 1.1em;
    line-height: 1.7;
    max-width: 600px;
    margin: 0 auto 25px auto;
  }

  .wish-btn {
    background: #fff;
    color: #ff5e7e;
    border: none;
    padding: 14px 30px;
    font-size: 1.1em;
    font-weight: bold;
    border-radius: 50px;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(0,0,0,0.15);
    animation: pulse 2s infinite;
    transition: transform 0.2s;
  }

  .wish-btn:hover {
    transform: scale(1.08);
  }

  #secret-wish {
    display: none;
    margin-top: 25px;
    padding: 20px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 15px;
    font-size: 1.15em;
    direction: rtl;
  }

  .posts-header {
    direction: rtl;
    text-align: right;
    font-size: 1.6em;
    color: #ff5e7e;
    margin-bottom: 20px;
    border-bottom: 2px solid #ffe0e6;
    padding-bottom: 8px;
  }

  .memory-card {
    background: #ffffff;
    border: 1px solid #ffe0e6;
    border-radius: 14px;
    padding: 18px 22px;
    margin-bottom: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.04);
    transition: transform 0.2s, box-shadow 0.2s;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .memory-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 20px rgba(255, 117, 140, 0.15);
  }

  .memory-card a {
    font-size: 1.2em;
    font-weight: bold;
    color: #333;
    text-decoration: none;
  }

  .memory-card a:hover {
    color: #ff5e7e;
  }

  .memory-date {
    color: #888;
    font-size: 0.9em;
  }
</style>

<div class="bday-hero">
  <h1>🎉 Happy Birthday Ya Khoukha! 🎂</h1>
  <div class="bday-arabic">كل سنة وأنتِ طيبة وبألف خير وسعادة ❤️</div>
  <p class="bday-message">
    Today is all about celebrating you and the light you bring into my life. Wishing you a year filled with endless laughter, big dreams coming true, and unforgettable moments.
  </p>
  <button class="wish-btn" onclick="celebrate()">✨ Make a Wish & Tap Me ✨</button>
  <div id="secret-wish">
    🌟 أمنيتي ليكي السنة دي إن كل أحلامك تتحقق وتفضلي دايماً مبسوطة ومحققة كل اللي بتتمنيه! 🎈🎁
  </div>
</div>

<h2 class="posts-header">📖 أهم حدث في حياتي اليوم</h2>

{% if site.posts.size > 0 %}
  {% for post in site.posts %}
    <div class="memory-card">
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span class="memory-date">
        <time datetime="{{ post.date | date_to_xmlschema }}">
          {{ post.date | date: "%B %-d, %Y" }}
        </time>
      </span>
    </div>
  {% endfor %}
{% else %}
  <p style="text-align: center; color: #777;">No posts published yet — stay tuned for memories! ✨</p>
{% endif %}

<script src="https://jsdelivr.net"></script>
<script>
  window.onload = function() {
    confetti({ particleCount: 100, spread: 70, origin: { y: 0.6 } });
  };

  function celebrate() {
    document.getElementById('secret-wish').style.display = 'block';
    confetti({ particleCount: 150, spread: 100, origin: { y: 0.6 } });
  }
</script>
