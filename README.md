
# Frontend-course<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Task 2</title>
    <style>
        table {
            border-collapse: collapse;
            width: 80%;
        }
        table, th, td {
            border: 4px solid black;
        }
        th, td {
            padding: 10px;
            text-align: center;
        }
    </style>
</head>
<body>

    <h2>Q1: Table</h2>

    <table>
        <tr>
            <th>Col 1</th>
            <th>Col 2</th>
            <th>Col 3</th>
            <th>Col 4</th>
            <th>Col 5</th>
        </tr>
        <tr>
            <td>Row1</td>
            <td>Row1</td>
            <td>Row1</td>
            <td>Row1</td>
            <td>Row1</td>
        </tr>
        <tr>
            <td>Row2</td>
            <td>Row2</td>
            <td>Row2</td>
            <td>Row2</td>
            <td>Row2</td>
        </tr>
        <tr>
            <td>Row3</td>
            <td>Row3</td>
            <td>Row3</td>
            <td>Row3</td>
            <td>Row3</td>
        </tr>
    </table>

    <hr>

    <h2>Q2: Form (New HTML Elements)</h2>

    <form>

        <!-- date -->
        <label>Select Date:</label>
        <input type="date"><br><br>

        <!-- color -->
        <label>Pick a Color:</label>
        <input type="color"><br><br>

        <!-- range -->
        <label>Volume:</label>
        <input type="range" min="0" max="100"><br><br>

        <!-- datalist -->
        <label>Choose a Browser:</label>
        <input list="browsers">
        <datalist id="browsers">
            <option value="Chrome">
            <option value="Firefox">
            <option value="Edge">
            <option value="Safari">
        </datalist><br><br>

        <!-- meter -->
        <label>Skill Level:</label>
        <meter value="7" min="0" max="10"></meter><br><br>

        <!-- progress -->
        <label>Progress:</label>
        <progress value="60" max="100"></progress><br><br>

        <!-- details / summary -->
        <details>
            <summary>More Information</summary>
            <p>This is a new HTML element used to hide/show content.</p>
        </details>

    </form>

</body>
</html>
