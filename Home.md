<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Abraham Franco | Links</title>
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #fff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        .container {
            background: #000;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            max-width: 400px;
            width: 90%;
            color: white;
        }
        .profile-pic {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin: 0 auto;
            display: block;
        }
        h1 {
            font-size: 24px;
            margin: 10px 0;
        }
        p {
            color: #ccc;
            margin-bottom: 20px;
            text-align: center;
        }
        .link-button {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            background-color: #fff;
            color: #000;
            text-decoration: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }
        .link-button i {
            margin-right: 10px;
        }
        .link-button:hover {
            background-color: #f0f0f0;
        }
        /* Vibrating "FREE GIFT" button */
        .gift-button {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: red;
            color: white;
            border: none;
            border-radius: 50%;
            padding: 15px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: vibrate 1s infinite;
        }
        .gift-button i {
            margin-right: 5px;
        }
        /* Vibrate animation */
        @keyframes vibrate {
            0% { transform: translate(0); }
            20% { transform: translate(-2px, 2px); }
            40% { transform: translate(2px, -2px); }
            60% { transform: translate(-2px, 2px); }
            80% { transform: translate(2px, -2px); }
            100% { transform: translate(0); }
        }
        /* Popup styling */
        #popup {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background-color: #000;
            color: white;
            padding: 20px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
            z-index: 1000;
            border-radius: 10px;
            max-width: 300px;
            width: 90%;
            text-align: center;
        }
        #popup h2 {
            margin-top: 20px; /* Add margin to avoid overlap with close button */
            font-size: 20px;
        }
        #popup p {
            font-size: 16px;
            margin: 10px 0;
            line-height: 1.5;
        }
        #popup input[type="email"] {
            width: 80%;
            padding: 10px;
            margin: 10px 0;
            border: none;
            border-radius: 5px;
        }
        #popup button {
            padding: 10px 20px;
            background-color: #fff;
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        #popup button:hover {
            background-color: #f0f0f0;
        }
        /* Close (X) button styling */
        .close-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: none;
            border: none;
            font-size: 20px;
            color: white;
            cursor: pointer;
        }
        /* Overlay for popup */
        #overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 500;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Profile Picture -->
        <img src="https://pbs.twimg.com/profile_images/1833639113796300800/dliLZwe0_400x400.jpg" alt="Profile Picture" class="profile-pic">

        <!-- Name and Bio -->
        <h1>Abraham Franco</h1>
        <p><strong>Freelance Copywriter. ✍️ 📈</strong></p>
        <p>Writing Strategic & Persuasive Advertisements for businesses.</p>
        <p>Turning words into revenue, one line at a time 💡.</p>

        <!-- Links with Icons -->
        <a href="https://instagram.com/abefrn" target="_blank" class="link-button"><i class="fab fa-instagram"></i>Instagram</a>
        <a href="https://x.com/abefrn" target="_blank" class="link-button"><i class="fab fa-twitter"></i>X</a>
        <a href="https://www.youtube.com/@abefrnco" target="_blank" class="link-button"><i class="fab fa-youtube"></i>YouTube</a>
        <a href="https://towering-shell-fa4.notion.site/My-Portfolio-118c08d5d5df805b90ebd9f6cd0f22f2" target="_blank" class="link-button"><i class="fas fa-briefcase"></i>Portfolio</a>
    </div>

    <!-- Vibrating "FREE GIFT" Button -->
    <button class="gift-button" onclick="showPopup()"><i class="fas fa-gift"></i>FREE GIFT</button>

    <!-- Email Signup Popup -->
    <div id="popup">
        <button class="close-btn" onclick="closePopup()">×</button>
        <h2>Financial freedom is at the tip of your fingertips.</h2>
        <p>Instantly get access to $10,000 and 4,380 hours of Copywriting knowledge all for free.</p>
        <p>All you have to do is type in your email, and every day I'll send you free valuable copywriting advice that you can implement instantly and finally start making some wifi money 💸.</p>
        <p>Are you ready to go from 0-10k a Month?</p>
        <input type="email" id="email" placeholder="Enter your email">
        <button onclick="subscribe()">Yes, Sign up!</button>
    </div>

    <!-- Overlay for the popup -->
    <div id="overlay"></div>

    <script>
        function showPopup() {
            document.getElementById('popup').style.display = 'block';
            document.getElementById('overlay').style.display = 'block';
        }

        function closePopup() {
            document.getElementById('popup').style.display = 'none';
            document.getElementById('overlay').style.display = 'none';
        }

        function subscribe() {
            var email = document.getElementById('email').value;
            if (email) {
                alert('Thank you for subscribing! Get ready to receive top copywriting tips!');
                closePopup();
                // Add your email subscription logic here
            } else {
                alert('Please enter a valid email.');
            }
        }
    </script>
</body>
</html>
