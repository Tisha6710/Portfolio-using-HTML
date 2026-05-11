# Portfolio-using-HTML
<!DOCTYPE html>
<html>
<head>
    <title>My Portfolio</title>
</head>

<body>

<header>
    <h1>My Portfolio</h1>
</header>

<nav>
    <a href="#">Home</a> |
    <a href="#">About</a>
</nav>

<section>
    <h1>Tisha Lamba</h1>
    <p>
        Hi, my name is Tisha and I am 19 years old. 
        Currently I am pursuing Computer Science.
    </p>

    <img width="200px" 
    src="https://www.shutterstock.com/shutterstock/photos/1554086789/display_1500/stock-photo-close-up-portrait-of-yong-woman-casual-portrait-in-positive-view-big-smile-beautiful-model-posing-1554086789.jpg" 
    alt="profile image">
</section>

<section>
    <h2>My Skills</h2>
    <ul>
        <li>C</li>
        <li>Java</li>
        <li>C++</li>
    </ul>
</section>

<section>
    <h2>My Goals</h2>
    <ol>
        <li>Engineer</li>
        <li>Freelancer</li>
    </ol>
</section>

<section>
    <h2>My Marks</h2>
    <table border="1">
        <tr>
            <th>Subject</th>
            <th>Marks</th>
        </tr>

        <tr>
            <td>English</td>
            <td>100</td>
        </tr>

        <tr>
            <td>Math</td>
            <td>80</td>
        </tr>

        <tr>
            <td>Science</td>
            <td>78</td>
        </tr>
    </table>
</section>

<section>
    <h2>Contact Me</h2>

    <form>
        <label>Name:</label><br>
        <input type="text" placeholder="Enter name"><br><br>

        <label>Email:</label><br>
        <input type="email" placeholder="Enter email"><br><br>

        <label>Category:</label><br>
        <select>
            <option>Soft Skills</option>
            <option>Hard Skills</option>
            <option>Performance</option>
        </select><br><br>

        <label>Message:</label><br>
        <textarea placeholder="Enter message"></textarea><br><br>

        <button type="submit">Submit</button>
    </form>
</section>

<section>
    <h2>My Video</h2>
    <video width="300" controls>
        <source src="video.mp4" type="video/mp4">
    </video>
</section>

<footer>
    <p>© 2026 Tisha | No Copyright</p>
</footer>

</body>
</html>
