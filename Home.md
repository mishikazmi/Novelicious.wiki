## ## 
![Screenshot_20240808-001651](https://github.com/user-attachments/assets/d6955d9f-35a8-4790-a1c3-157fdc9e19dd)
Welcome to the Novelicious wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Welcome to My Novels</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(to bottom right, #f8f9fa, #e0e7ff);
      color: #333;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      text-align: center;
      padding: 2rem;
    }

    header h1 {
      font-size: 3rem;
      color: #4b3f72;
      margin-bottom: 1rem;
    }

    p {
      font-size: 1.2rem;
      max-width: 600px;
      margin-bottom: 2rem;
    }

    .button {
      padding: 0.75rem 2rem;
      font-size: 1rem;
      background-color: #6c5ce7;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      text-decoration: none;
      transition: background 0.3s ease;
    }

    .button:hover {
      background-color: #4b3f72;
    }
  </style>
</head>
<body>
  <header>
    <h1>Welcome to My Novel World</h1>
    <p>Immerse yourself in stories that speak to the soul. Read heart-touching novels crafted with emotion and imagination.</p>
    <a href="library.html" class="button">Read Now</a>
  </header>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Novels</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f9f9f9;
      color: #333;
    }

    header {
      background-color: #6c5ce7;
      color: white;
      padding: 1.5rem;
      text-align: center;
    }

    .book-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      padding: 2rem;
      gap: 1.5rem;
    }

    .book {
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      padding: 1rem;
      width: 250px;
      cursor: pointer;
      transition: 0.3s ease;
    }

    .book:hover {
      transform: translateY(-5px);
    }

    .reader {
      display: none;
      padding: 2rem;
      max-width: 800px;
      margin: auto;
    }

    .reader h2 {
      margin-top: 0;
    }

    .back-button {
      margin-top: 1rem;
      background: #6c5ce7;
      color: white;
      border: none;
      padding: 0.5rem 1.5rem;
      border-radius: 5px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <header>
    <h1>Read My Novels</h1>
    <p>Select a story to begin your journey.</p>
  </header>

  <section class="book-list" id="bookList">
    <div class="book" onclick="openBook('Dhundly Aks', 'Chapter 1: It was a foggy morning...')">
      <h3>Dhundly Aks</h3>
      <p>Mystery and self-discovery wrapped in shadows.</p>
    </div>

    <div class="book" onclick="openBook('Main Kon', 'Chapter 1: Who am I?...')">
      <h3>Main Kon</h3>
      <p>A deep psychological tale about identity.</p>
    </div>

    <div class="book" onclick="openBook('Dhund Main Chupi Roshni', 'Chapter 1: Hidden light within the mist...')">
      <h3>Dhund Main Chupi Roshni</h3>
      <p>Finding hope in the darkest places.</p>
    </div>
  </section>

  <section class="reader" id="reader">
    <h2 id="bookTitle"></h2>
    <p id="bookContent"></p>
    <button class="back-button" onclick="goBack()">Back to Library</button>
  </section>

  <script>
    function openBook(title, content) {
      document.getElementById('bookList').style.display = 'none';
      document.getElementById('reader').style.display = 'block';
      document.getElementById('bookTitle').innerText = title;
      document.getElementById('bookContent').innerText = content;
    }

    function goBack() {
      document.getElementById('reader').style.display = 'none';
      document.getElementById('bookList').style.display = 'flex';
    }
  </script>

</body>
</html>