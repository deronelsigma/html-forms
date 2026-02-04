# html-forms
!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Formulario de Registro</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <form>
        <label for="name">name</label>
        <input type="text" id="name" placeholder="Enter your name">

        <br> <label for="email">email</label>
        <input type="email" id="email" placeholder="enter your email">

        <label for="password">password</label>
        <input type="password" id="password" placeholder="enter your password">

        <label for="phone">phone</label>
        <input type="tel" id="phone" placeholder="enter your phone">

        <input type="checkbox">
        <input type="radio">

        <br>

        <textarea cols="40" rows="6"></textarea>

        <br>

        <select>
            <option value="option one">email</option>
            <option value="option two">option two</option>
            <option value="option three">option three</option>
        </select>

        <br><br>

        <input type="submit" value="submit">
    </form>

</body>
</html>
