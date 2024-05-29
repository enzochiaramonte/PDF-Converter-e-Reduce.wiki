Página Web

<!DOCTYPE html>
<html>
<head>
 <title>Conversao de PDF e Reducao de Resolucao</title>
</head>
<body>
 <h1> Conversao de PDF e Reducao de Resolucao </h1>
 
 <h2>Converter PDF para TXT</h2>
 <form action="/convert-to-txt" method="post" enctype="multipart/form-data">
 <label for="file">Selecionar PDF:</label>
 <input type="file" id="file" name="file">
 <button type="submit">Converter</button>
 </form>
 <h2>Reduzir resolucao do PDF</h2>
 <form action="/reduce-resolution" method="post" enctype="multipart/form-data">
 <label for="file">Selecione PDF:</label>
 <input type="file" id="file" name="file"><br><br>
 <label for="resolution">Selecione Resolucao:</label>
 <select id="resolution" name="resolution">
 <option value="screen">Tela (72 dpi)</option>
 </select><br><br>
 <button type="submit">Reduzir Resolucao</button>
 </form>
</body>
</html>