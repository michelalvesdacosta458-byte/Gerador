# Gerador
key
status (ativa / usada / expirada)
data_criacao
data_expiracao
usuario (opcional)

function gerarKey($tamanho = 16) {
    $chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
    $key = '';
    for ($i = 0; $i < $tamanho; $i++) {
        $key .= $chars[rand(0, strlen($chars) - 1)];
    }
    return $key;
}

$key = gerarKey();
data_expiracao = data_criacao + dias
<?php
// CONFIGURAÇÃO
$host = 'localhost';
$db   = 'painel_keys';
$user = 'root';
$pass = '';

$conn = new mysqli($host, $user, $pass, $db);
if ($conn->connect_error) die('Erro DB');

// GERAR KEY
function gerarKey($tam = 16){
    $c = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
    $k = '';
    for($i=0;$i<$tam;$i++) $k .= $c[rand(0, strlen($c)-1)];
    return 'FFP-' . chunk_split($k,4,'-');
}

// AÇÃO GERAR
if(isset($_POST['gerar'])){
    $dias = intval($_POST['dias']);
    $key = gerarKey();
    $exp = date('Y-m-d H:i:s', strtotime("+$dias days"));
    $stmt = $conn->prepare("INSERT INTO keys_licencas (license_key, status, expira_em) VALUES (?, 'ativa', ?)");
    $stmt->bind_param('ss', $key, $exp);
    $stmt->execute();
}

// LISTAR
$keys = $conn->query("SELECT * FROM keys_licencas ORDER BY id DESC");
?>

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Painel de Keys</title>
<style>
body{font-family:Arial;background:#0b0f12;color:#fff;padding:20px}
.card{background:#111;padding:15px;border-radius:10px;margin-bottom:20px}
button{padding:10px;border:none;border-radius:8px;cursor:pointer}
input,select{padding:8px;border-radius:6px;border:none}
table{width:100%;border-collapse:collapse}
th,td{padding:8px;border-bottom:1px solid #333;text-align:left}
</style>
</head>
<body>

<div class="card">
<h2>Gerar Key</h2>
<form method="post">
<select name="dias">
<option value="1">1 Dia</option>
<option value="7">7 Dias</option>
<option value="30">30 Dias</option>
</select>
<button name="gerar">Gerar</button>
</form>
</div>

<div class="card">
<h2>Keys Geradas</h2>
<table>
<tr><th>Key</th><th>Status</th><th>Expira</th></tr>
<?php while($k = $keys->fetch_assoc()): ?>
<tr>
<td><?= $k['license_key'] ?></td>
<td><?= $k['status'] ?></td>
<td><?= $k['expira_em'] ?></td>
</tr>
<?php endwhile; ?>
</table>
</div>

</body>
</html>
