<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
  <title>Valentine 💘</title>

  <style>
    :root {
      --pink1: #ffd6e7;
      --pink2: #ffeef6;
      --card: #ffffffcc;
      --accent: #ff3b7a;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100svh;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at top, var(--pink2), var(--pink1));
      font-family: "Segoe UI", system-ui, sans-serif;
      padding: 16px;
    }

    .poster {
      width: min(720px, 95vw);
      padding: 36px 28px;
      background: var(--card);
      backdrop-filter: blur(12px);
      border-radius: 26px;
      text-align: center;
      box-shadow: 0 20px 60px rgba(0,0,0,.18);
    }

    .art {
      width: min(260px, 80vw);
      margin: 0 auto 20px;
      display: block;
      filter: drop-shadow(0 12px 18px rgba(0,0,0,.15));
    }

    h1 {
      font-size: clamp(28px, 4.5vw, 48px);
      line-height: 1.2;
      margin: 12px 0;
      color: #111;
    }

    .sub {
      margin-top: 12px;
      font-size: 16px;
      opacity: 0.75;
    }

    .heart {
      color: var(--accent);
    }
  </style>
</head>

<body>

  <main class="poster">

    <!-- Cute animal + heart illustration -->
    <svg class="art" viewBox="0 0 320 240" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="fur" x1="0" x2="1">
          <stop offset="0" stop-color="#f7c7a1"/>
          <stop offset="1" stop-color="#f2a97b"/>
        </linearGradient>
        <linearGradient id="heart" x1="0" x2="1">
          <stop offset="0" stop-color="#ff4d7d"/>
          <stop offset="1" stop-color="#ff1f68"/>
        </linearGradient>
      </defs>

      <path d="M250 50 C250 33 270 25 282 38
               C294 25 314 33 314 50
               C314 78 282 92 282 106
               C282 92 250 78 250 50Z"
            fill="url(#heart)"/>

      <path d="M90 120 C90 70 140 40 190 60
               C240 40 290 70 290 120
               C290 180 240 210 190 210
               C140 210 90 180 90 120Z"
            fill="url(#fur)"/>

      <path d="M110 92 L95 55 L140 78 Z" fill="#f2a97b"/>
      <path d="M270 92 L285 55 L240 78 Z" fill="#f2a97b"/>

      <circle cx="160" cy="130" r="8"/>
      <circle cx="220" cy="130" r="8"/>

      <path d="M190 144 C186 144 182 148 182 152
               C182 160 190 164 190 170
               C190 164 198 160 198 152
               C198 148 194 144 190 144Z"
            fill="#ff7aa2"/>
    </svg>

    <!-- Main question -->
    <h1>
      Talya,<br />
      can u be my Valentine?
      <span class="heart">💘</span>
    </h1>

    <div class="sub">
      I had to ask… 💕
    </div>

  </main>

</body>
</html>
