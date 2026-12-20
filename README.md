# fake-fc
soccer
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FC Pitch Clone — Winter Wonders Edition</title>
  <style>
    * { box-sizing: border-box; user-select: none; }
    body {
      margin: 0; background: #07110d; color: #eef7f2;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      display: flex; flex-direction: column; align-items: center; min-height: 100vh;
    }
    .topbar {
      width: min(1040px, 100vw); display: flex; justify-content: space-between; align-items: center;
      padding: 10px 14px; background: #0d2119; border-bottom: 1px solid #1e4635; gap: 10px; flex-wrap: wrap;
    }
    .badge { background: #16a34a; color: #051109; font-weight: 700; padding: 4px 10px; border-radius: 999px; font-size: 12px; }
    .tabs button {
      background: #133024; color: #d7f5e3; border: 1px solid #285d47;
      padding: 6px 12px; border-radius: 8px; cursor: pointer; font-weight: 600;
    }
    .tabs button.active { background: #22c55e; color: #06130b; border-color: #22c55e; }
    .stage { position: relative; width: min(1040px, 100vw); aspect-ratio: 16/9; background: #0c2419; overflow: hidden; }
    canvas { width: 100%; height: 100%; display: block; }
    .hud-score {
      position: absolute; top: 14px; left: 14px; display: flex; align-items: center; gap: 8px;
      background: rgba(6, 15, 11, 0.85); border: 1px solid rgba(255,255,255,0.16);
      padding: 6px 12px; border-radius: 8px; font-weight: 700; font-size: 14px;
    }
    .clock { background: #22c55e; color: #05130a; padding: 2px 7px; border-radius: 5px; font-variant-numeric: tabular-nums; }
    .controls-hint {
      position: absolute; bottom: 10px; left: 50%; transform: translateX(-50%);
      background: rgba(6, 15, 11, 0.78); padding: 5px 12px; border-radius: 999px; font-size: 12px; white-space: nowrap;
    }
    .event-panel {
      display: none; width: min(1040px, 100vw); padding: 18px; background: #0b1c15;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px;
    }
    .event-panel.active { display: grid; }
    .card {
      background: #122b20; border: 1px solid #255440; border-radius: 12px; padding: 14px;
    }
    .card h3 { margin: 0 0 6px; font-size: 15px; color: #86efac; }
    .card p { margin: 0; font-size: 13px; color: #cce7d8; line-height: 1.45; }
    .toast {
      position: absolute; top: 14px; right: 14px; background: rgba(20, 83, 45, 0.92);
      border: 1px solid #4ade80; padding: 6px 12px; border-radius: 8px; font-size: 12px; font-weight: 600;
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div style="display:flex;align-items:center;gap:8px;">
      <span class="badge">WINTER WONDERS • DEC 17 – JAN 14</span>
      <strong>FC Pitch Clone</strong>
    </div>
    <div class="tabs">
      <button id="tabMatch" class="active">Trận đấu (CHE vs LIV)</button>
      <button id="tabEvent">Sự kiện Winter Wonders</button>
    </div>
  </div>

  <div class="stage" id="matchStage">
    <canvas id="pitch" width="1040" height="585"></canvas>
    <div class="hud-score">
      <span>CHE</span><span id="scoreHome">0</span><span>-</span><span id="scoreAway">0</span>
      <span class="clock" id="clock">05:05</span><span>LIV</span>
    </div>
    <div class="toast" id="toast">Sẵn sàng — D: Tiến | A: Lùi | W: Trái | S: Phải | E: Chuyền | Q: Chọc khe | Shift: Skill | Space: Sút</div>
    <div class="controls-hint">D: Tiến · A: Lùi · W: Trái · S: Phải · E: Chuyền · Q: Chọc khe · Shift: Skill/Chạy · Space: Sút</div>
  </div>

  <div class="event-panel" id="eventPanel">
    <div class="card">
      <h3>Festive Finds & Winter Market</h3>
      <p>Thu thập vật phẩm mùa đông qua trận đấu/kỹ năng rồi đổi Reward Tokens tại Winter Market.</p>
    </div>
    <div class="card">
      <h3>Gauntlet Mode (Sân Tuyết)</h3>
      <p>Chuỗi thử thách PvE nâng độ khó dần để tích sao và tài nguyên mùa lễ hội.</p>
    </div>
    <div class="card">
      <h3>Mốc Thưởng Tham Chiếu</h3>
      <p>Lựa chọn 121 OVR (Palmer, James, João Pedro) và mốc Star Pass Kevin De Bruyne 122 OVR.</p>
    </div>
  </div>

  <script>
    const canvas = document.getElementById('pitch');
    const ctx = canvas.getContext('2d');
    const toast = document.getElementById('toast');
    const scoreHomeEl = document.getElementById('scoreHome');
    const scoreAwayEl = document.getElementById('scoreAway');
    const clockEl = document.getElementById('clock');

    const tabMatch = document.getElementById('tabMatch');
    const tabEvent = document.getElementById('tabEvent');
    const matchStage = document.getElementById('matchStage');
    const eventPanel = document.getElementById('eventPanel');

    tabMatch.onclick = () => {
      tabMatch.classList.add('active'); tabEvent.classList.remove('active');
      matchStage.style.display = 'block'; eventPanel.classList.remove('active');
    };
    tabEvent.onclick = () => {
      tabEvent.classList.add('active'); tabMatch.classList.remove('active');
      matchStage.style.display = 'none'; eventPanel.classList.add('active');
    };

    const keys = {};
    let scoreHome = 0, scoreAway = 0, simSec = 5 * 60 + 5;
    let skillCooldown = 0, shotCooldown = 0;

    const home = [
      { name: 'Palmer', x: 560, y: 295, vx: 0, vy: 0, active: true },
      { name: 'LW',     x: 500, y: 175, vx: 0, vy: 0, active: false },
      { name: 'RW',     x: 510, y: 420, vx: 0, vy: 0, active: false },
      { name: 'CM',     x: 360, y: 295, vx: 0, vy: 0, active: false },
    ];
    const away = [
      { name: 'GK',     x: 935, y: 295, vy: 1.5 },
      { name: 'van Dijk',x: 750, y: 270, vy: 0 },
      { name: 'CB',     x: 760, y: 375, vy: 0 },
    ];
    const ball = { x: 575, y: 295, vx: 0, vy: 0, owner: home[0] };

    function notify(msg) {
      toast.textContent = msg;
    }

    function activePlayer() {
      return home.find(p => p.active) || home[0];
    }

    function passBall(toThrough = false) {
      const cur = activePlayer();
      if (ball.owner !== cur) return;
      const candidates = home.filter(p => p !== cur);
      candidates.sort((a, b) => (b.x - a.x));
      const target = candidates[0];
      const dx = target.x - cur.x + (toThrough ? 95 : 0);
      const dy = target.y - cur.y;
      const len = Math.hypot(dx, dy) || 1;
      const speed = toThrough ? 11.5 : 9;
      ball.owner = null;
      ball.vx = (dx / len) * speed;
      ball.vy = (dy / len) * speed;
      home.forEach(p => p.active = (p === target));
      notify(toThrough ? 'Q — Chọc khe!' : 'E — Chuyền bóng!');
    }

    function shootBall() {
      const cur = activePlayer();
      if (shotCooldown > 0) return;
      if (ball.owner === cur) {
        const goalX = 955, goalY = 295 + (Math.random() - 0.5) * 70;
        const dx = goalX - ball.x, dy = goalY - ball.y;
        const len = Math.hypot(dx, dy) || 1;
        ball.owner = null;
        ball.vx = (dx / len) * 15;
        ball.vy = (dy / len) * 15;
        shotCooldown = 25;
        notify('Space — Sút!');
      }
    }

    function doSkill() {
      const cur = activePlayer();
      if (skillCooldown > 0) return;
      cur.vx += 7.5;
      cur.vy += (keys['KeyW'] ? -4 : keys['KeyS'] ? 4 : -2.5);
      skillCooldown = 45;
      notify('Shift — Skill & Tăng tốc!');
    }

    window.addEventListener('keydown', e => {
      if (['Space','ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.code)) e.preventDefault();
      if (!keys[e.code]) {
        if (e.code === 'KeyE') passBall(false);
        if (e.code === 'KeyQ') passBall(true);
        if (e.code === 'Space') shootBall();
        if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') doSkill();
      }
      keys[e.code] = true;
    });
    window.addEventListener('keyup', e => { keys[e.code] = false; });

    function update() {
      if (skillCooldown > 0) skillCooldown--;
      if (shotCooldown > 0) shotCooldown--;

      // Theo đúng yêu cầu: D tiến (phải), A lùi (trái), W trái (lên), S phải (xuống)
      const cur = activePlayer();
      const sprint = (keys['ShiftLeft'] || keys['ShiftRight']) ? 1.45 : 1;
      const baseSpeed = 3.4 * sprint;

      let mx = 0, my = 0;
      if (keys['KeyD']) mx += 1;
      if (keys['KeyA']) mx -= 1;
      if (keys['KeyW']) my -= 1;
      if (keys['KeyS']) my += 1;
      if (mx || my) {
        const len = Math.hypot(mx, my);
        cur.vx = (mx / len) * baseSpeed;
        cur.vy = (my / len) * baseSpeed;
      } else {
        cur.vx *= 0.82;
        cur.vy *= 0.82;
      }

      home.forEach(p => {
        if (!p.active) {
          // Hỗ trợ chạy chỗ nhẹ
          const targetX = Math.max(140, Math.min(860, ball.x - 90 + (p.name === 'LW' ? -40 : p.name === 'RW' ? 30 : -140)));
          p.vx += (targetX - p.x) * 0.015;
          p.vx *= 0.9;
          p.vy *= 0.9;
        }
        p.x = Math.max(70, Math.min(960, p.x + p.vx));
        p.y = Math.max(95, Math.min(525, p.y + p.vy));
      });

      // GK di chuyển trong khung thành
      const gk = away[0];
      gk.y += gk.vy;
      if (gk.y < 245 || gk.y > 345) gk.vy *= -1;

      if (ball.owner) {
        ball.x = ball.owner.x + 12;
        ball.y = ball.owner.y + 4;
      } else {
        ball.x += ball.vx;
        ball.y += ball.vy;
        ball.vx *= 0.975;
        ball.vy *= 0.975;

        // Chạm cầu thủ
        for (const p of home) {
          if (Math.hypot(p.x - ball.x, p.y - ball.y) < 18 && shotCooldown < 12) {
            ball.owner = p;
            home.forEach(h => h.active = (h === p));
            break;
          }
        }
        // GK cản phá
        if (Math.hypot(gk.x - ball.x, gk.y - ball.y) < 22) {
          ball.vx = -7;
          ball.vy = (Math.random() - 0.5) * 6;
          notify('Thủ môn LIV cản phá!');
        }
        // Bàn thắng
        if (ball.x > 955 && ball.y > 240 && ball.y < 350) {
          scoreHome++;
          scoreHomeEl.textContent = scoreHome;
          notify('VÀO! CHE ghi bàn!');
          ball.x = 520; ball.y = 295; ball.vx = 0; ball.vy = 0; ball.owner = home[0];
          home.forEach((p, i) => p.active = (i === 0));
        }
        if (ball.x < 60 || ball.x > 980) ball.vx *= -0.6;
        if (ball.y < 90 || ball.y > 530) ball.vy *= -0.6;
      }

      simSec += 1 / 60;
      const m = String(Math.floor(simSec / 60)).padStart(2, '0');
      const s = String(Math.floor(simSec % 60)).padStart(2, '0');
      clockEl.textContent = `${m}:${s}`;
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Khán đài & tuyết Winter Wonders nhẹ
      ctx.fillStyle = '#182622';
      ctx.fillRect(0, 0, canvas.width, 82);

      // Mặt sân kẻ sọc
      const stripes = 10;
      for (let i = 0; i < stripes; i++) {
        ctx.fillStyle = i % 2 === 0 ? '#2f8548' : '#26733d';
        ctx.fillRect(40 + i * 96, 82, 96, 465);
      }

      // Đường biên & vòng cấm
      ctx.strokeStyle = 'rgba(255,255,255,0.75)';
      ctx.lineWidth = 2.5;
      ctx.strokeRect(55, 96, 930, 436);
      ctx.beginPath();
      ctx.moveTo(520, 96); ctx.lineTo(520, 532);
      ctx.arc(520, 314, 68, 0, Math.PI * 2);
      ctx.stroke();
      ctx.strokeRect(845, 210, 140, 208); // Khung thành phải

      // Cầu thủ đội khách (LIV - đỏ)
      away.forEach(p => {
        ctx.fillStyle = '#dc2626';
        ctx.beginPath(); ctx.arc(p.x, p.y, 11, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#fff'; ctx.font = '11px sans-serif'; ctx.fillText(p.name, p.x - 18, p.y - 15);
      });

      // Cầu thủ đội nhà (CHE - xanh)
      home.forEach(p => {
        if (p.active) {
          ctx.strokeStyle = '#4ade80'; ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.arc(p.x, p.y, 16, 0, Math.PI * 2); ctx.stroke();
        }
        ctx.fillStyle = '#2563eb';
        ctx.beginPath(); ctx.arc(p.x, p.y, 11, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#fff'; ctx.font = '11px sans-serif'; ctx.fillText(p.name, p.x - 18, p.y - 15);
      });

      // Bóng
      ctx.fillStyle = '#f8fafc';
      ctx.beginPath(); ctx.arc(ball.x, ball.y, 6, 0, Math.PI * 2); ctx.fill();
    }

    function loop() { update(); draw(); requestAnimationFrame(loop); }
    loop();
  </script>
</body>
</html>
