# Ex09 Event Registration Web Application
## Date:18/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Pink Matter | Event Registration ♡</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Quicksand:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <link rel="stylesheet" href="style.css">
</head>

<body>

  <!-- FLOATING DOODLES -->
  <div class="doodle d1">🎀</div>
  <div class="doodle d2">♡</div>
  <div class="doodle d3">✧</div>
  <div class="doodle d4">🍒</div>
  <div class="doodle d5">୨୧</div>
  <div class="doodle d6">💗</div>

  <!-- NAVIGATION -->
  <header>
    <div class="logo">pink matter ♡</div>
    <a href="#register" class="nav-link">
      GET YOUR SPOT ✧
    </a>
  </header>

  <!-- MAIN CONTENT -->
  <section class="main">

    <!-- LEFT SIDE -->
    <div class="left">

      <span class="tag">
        ✧ THE CUTEST EVENT OF THE YEAR ✧
      </span>

      <h1>
        Pretty moments.<br>
        <span>Perfect memories.</span>
      </h1>

      <p class="description">
        Life is a party, dress like it! 💋

        Get ready for a day filled with music, creativity,
        laughter and unforgettable memories.

        Your next favourite memory starts here.
      </p>

      <!-- EVENT DETAILS -->
      <div class="event-details">

        <div>📅 <span>18 January 2027</span></div>

        <div>⏰ <span>10:00 AM onwards</span></div>

        <div>📍 <span>College Auditorium</span></div>

      </div>

      <div class="little-note">
        xoxo, see you there! 💌
      </div>

    </div>

    <!-- REGISTRATION FORM -->
    <div class="form-card" id="register">

      <div class="form-heading">
        You're invited, darling! 🎀
      </div>

      <p class="subheading">
        A little information before the magic begins ♡
      </p>

      <form id="registrationForm">

        <label for="name">YOUR NAME ♡</label>
        <input
          type="text"
          id="name"
          placeholder="Enter your lovely name"
          required
        >

        <label for="email">EMAIL ADDRESS 💌</label>
        <input
          type="email"
          id="email"
          placeholder="you@example.com"
          required
        >

        <label for="phone">PHONE NUMBER ☎</label>
        <input
          type="tel"
          id="phone"
          placeholder="Enter 10-digit number"
          pattern="[0-9]{10}"
          maxlength="10"
          required
        >

        <label for="college">COLLEGE / ORGANIZATION 🎀</label>
        <input
          type="text"
          id="college"
          placeholder="Where are you from?"
          required
        >

        <label for="event">CHOOSE YOUR EVENT ✧</label>
        <select id="event" required>
          <option value="">Select your favourite</option>
          <option>Music & Dance</option>
          <option>Technical Events</option>
          <option>Art & Creativity</option>
          <option>Games & Fun</option>
          <option>Fashion & Lifestyle</option>
        </select>

        <label for="participants">NUMBER OF PARTICIPANTS ♡</label>
        <select id="participants" required>
          <option value="">Select participants</option>
          <option>1</option>
          <option>2</option>
          <option>3</option>
          <option>4</option>
        </select>

        <button type="submit">
          COUNT ME IN! ♡
        </button>

        <p class="form-footer">
          made with love & a little cherry magic 🍒
        </p>

      </form>

      <!-- SUCCESS MESSAGE -->
      <div id="success"></div>

    </div>

  </section>

  <!-- BOTTOM QUOTE -->
  <section class="quote-card">

    <span>♡ A LITTLE REMINDER ♡</span>

    <h2>
      Be your own kind of beautiful.
    </h2>

    <p>
      Good people. Good music. Pretty memories.
    </p>

    <div class="quote-doodle">
      🎀 ✧ 🍒 ✧ 💗
    </div>

  </section>

  <!-- FOOTER -->
  <footer>

    <p>pink matter ♡ 2027</p>

    <p>
      Stay pretty. Stay iconic. Stay unforgettable. 💋
    </p>

    <p>Made with ♡ and lots of pink!</p>

  </footer>

  <script src="script.js"></script>

</body>
</html>
```
## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/28445c0b-1055-4e79-8cd9-672c3aba176d" />

<img width="1920" height="1080" alt="Screenshot (19)" src="https://github.com/user-attachments/assets/1a59a89a-38b4-4cc0-b9eb-cac6c9e4be05" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
