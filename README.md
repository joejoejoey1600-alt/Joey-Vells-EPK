<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Joey Vells | Official EPK</title>
    <style>
        :root {
            --bg-color: #0a0a0a;
            --card-bg: #141414;
            --accent-color: #ff3366;
            --text-main: #ffffff;
            --text-dim: #b3b3b3;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
        body { background-color: var(--bg-color); color: var(--text-main); padding: 40px 20px; line-height: 1.6; }
        .container { max-width: 700px; margin: 0 auto; }
        header { text-align: center; margin-bottom: 40px; }
        h1 { font-size: 2.5rem; letter-spacing: 2px; margin-bottom: 5px; text-transform: uppercase; }
        .subtitle { color: var(--accent-color); font-weight: 600; text-transform: uppercase; font-size: 0.9rem; letter-spacing: 1px; }
        .bio-card { background: var(--card-bg); padding: 25px; border-radius: 12px; margin-bottom: 30px; border: 1px solid #222; }
        .section-title { font-size: 1.2rem; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 15px; color: var(--text-main); border-left: 3px solid var(--accent-color); padding-left: 10px; }
        .btn-list { display: flex; flex-direction: column; gap: 15px; }
        .btn { display: flex; align-items: center; justify-content: center; background: var(--card-bg); color: var(--text-main); text-decoration: none; padding: 16px; border-radius: 8px; font-weight: 600; border: 1px solid #333; transition: all 0.2s ease; }
        .btn:hover { background: var(--accent-color); border-color: var(--accent-color); transform: translateY(-2px); }
        .btn-primary { background: var(--accent-color); border-color: var(--accent-color); }
        .btn-primary:hover { background: #e02454; }
        footer { text-align: center; margin-top: 50px; color: var(--text-dim); font-size: 0.85rem; }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Joey Vells</h1>
        <p class="subtitle">Melodic Hip-Hop & R&B Artist</p>
    </header>

    <div class="bio-card">
        <h2 class="section-title">Biography</h2>
        <p style="color: var(--text-dim);">
            Blending Jersey City roots with a Marietta, Georgia sound, Joey Vells delivers smooth melodic hooks paired with understated confidence. Focusing on longevity, musical growth, and timeless delivery rather than passing trends, his music connects deeply through authentic storytelling and rich, atmospheric production.
        </p>
    </div>

    <div class="bio-card">
        <h2 class="section-title">Latest Release</h2>
        <p style="font-weight: bold; margin-bottom: 15px;">"No Distractions"</p>
        <div class="btn-list">
            <a href="https://spotify.com" target="_blank" class="btn btn-primary">🎧 Stream on Spotify</a>
            <a href="https://apple.com" target="_blank" class="btn">🎵 Stream on Apple Music</a>
        </div>
    </div>

    <div class="bio-card">
        <h2 class="section-title">Media & Socials</h2>
        <div class="btn-list">
            <a href="https://youtube.com" target="_blank" class="btn">🎥 Watch on YouTube</a>
            <a href="https://instagram.com" target="_blank" class="btn">📸 Follow on Instagram</a>
        </div>
    </div>

    <div class="bio-card">
        <h2 class="section-title">Contact & Booking</h2>
        <p style="color: var(--text-dim); text-align: center;">
            For features, bookings, or press inquiries, contact directly via Instagram or your primary booking email.
        </p>
    </div>

    <footer>
        <p>&copy; 2026 Joey Vells. All Rights Reserved.</p>
    </footer>
</div>

</body>
</html>
