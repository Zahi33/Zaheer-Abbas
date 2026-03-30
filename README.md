# Zaheer-Abbas
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dark Video Generator Tool</title>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    /* --- DARK THEME STYLING --- */
    :root {
      --bg-color: #121212;
      --primary-color: #1f1f1f;
      --accent-color: #4cafef;
      --text-color: #f5f5f5;
      --button-color: #2c2c2c;
      --button-hover: #4cafef;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Roboto', sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-color);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .container {
      background-color: var(--primary-color);
      padding: 30px;
      border-radius: 15px;
      width: 100%;
      max-width: 600px;
      text-align: center;
      box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }

    h1 {
      margin-bottom: 20px;
      font-size: 2em;
      color: var(--accent-color);
    }

    input[type="text"], input[type="file"] {
      width: 80%;
      padding: 10px;
      margin-bottom: 15px;
      border-radius: 8px;
      border: none;
      background-color: #2a2a2a;
      color: var(--text-color);
    }

    button {
      padding: 12px 25px;
      background-color: var(--button-color);
      color: var(--text-color);
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 1em;
      transition: background 0.3s;
    }

    button:hover {
      background-color: var(--button-hover);
      color: #fff;
    }

    video {
      margin-top: 20px;
      width: 100%;
      border-radius: 10px;
      background-color: #000;
    }

    .footer {
      margin-top: 15px;
      font-size: 0.85em;
      color: #aaa;
    }

  </style>
</head>
<body>

  <div class="container">
    <h1>🎥 Video Generator</h1>
    <input type="text" id="videoText" placeholder="Enter video description...">
    <br>
    <button onclick="generateVideo()">Generate Video</button>

    <video id="videoPlayer" controls></video>

    <div class="footer">Single Page Dark Video Generator | GitHub Ready</div>
  </div>

  <script>
    // --- VIDEO GENERATION LOGIC ---
    async function generateVideo() {
      const text = document.getElementById('videoText').value;
      const videoPlayer = document.getElementById('videoPlayer');

      if (!text) {
        alert('Please enter a video description!');
        return;
      }

      // Placeholder: Here you would call your AI/video API
      // For demo, we'll just load a sample video
      videoPlayer.src = "https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4";
      videoPlayer.play();

      // Optional: Simulate loading time
      console.log(`Generating video for: ${text}`);
    }
  </script>

</body>
</html>
