<html><head></head><body>
<h1>📌 <strong>Requisitos Funcionais (RF)</strong></h1>

Código | Descrição
-- | --
RF01 | O sistema deve permitir o cadastro de um novo paciente com os seguintes campos obrigatórios: nome completo, CPF, data de nascimento, endereço e telefone.
RF02 | O sistema deve validar se todos os campos obrigatórios foram preenchidos corretamente antes de permitir o cadastro.
RF03 | O sistema deve permitir a seleção de um convênio existente para associar ao paciente.


<hr>
<h1>🎬 <strong>Casos de Uso (UC)</strong></h1>
<hr>
<h2><strong>UC1 – Cadastro de Novo Paciente</strong></h2>
<p><strong>Requisito relacionado:</strong> <code inline="">RF01</code><br>
<strong>Ator principal:</strong> Atendente<br>
<strong>Pré-condições:</strong> Atendente autenticado e com acesso ao sistema.</p>
<h3><strong>Fluxo Principal</strong></h3>
<ol>
<li>
<p>O atendente seleciona a opção <strong>"Cadastrar novo paciente"</strong>.</p>
</li>
<li>
<p>O sistema exibe a tela com os campos obrigatórios.</p>
</li>
<li>
<p>O atendente preenche as informações do novo paciente.</p>
</li>
<li>
<p>O atendente clica em <strong>Salvar</strong>.</p>
</li>
<li>
<p>O sistema exibe a mensagem: <strong>"Cadastro realizado com sucesso"</strong>.</p>
</li>
</ol>
<h3><strong>Pós-condição</strong></h3>
<ul>
<li>
<p>O paciente é salvo corretamente no sistema.</p>
</li>
</ul>
<hr>
<h2><strong>UC2 – Verificação dos Campos Obrigatórios</strong></h2>
<p><strong>Requisito relacionado:</strong> <code inline="">RF02</code><br>
<strong>Ator principal:</strong> Sistema<br>
<strong>Pré-condições:</strong> Atendente autenticado.</p>
<h3><strong>Fluxo Principal</strong></h3>
<ol>
<li>
<p>O atendente acessa a tela de cadastro.</p>
</li>
<li>
<p>O sistema exibe os campos obrigatórios.</p>
</li>
<li>
<p>O atendente preenche parte ou a totalidade dos campos.</p>
</li>
<li>
<p>O atendente solicita a ação <strong>Salvar</strong>.</p>
</li>
<li>
<p>O sistema verifica os campos obrigatórios:</p>
<ul>
<li>
<p>Se houver campos inválidos ou vazios → exibe mensagem de erro e bloqueia o cadastro.</p>
</li>
<li>
<p>Se todos estiverem válidos → salva o cadastro.</p>
</li>
</ul>
</li>
</ol>
<h3><strong>Pós-condição</strong></h3>
<ul>
<li>
<p>O cadastro só é efetivado se <strong>todos</strong> os campos obrigatórios forem válidos.</p>
</li>
</ul>
<hr>
<h2><strong>UC3 – Seleção de Convênio para o Paciente</strong></h2>
<p><strong>Requisito relacionado:</strong> <code inline="">RF03</code><br>
<strong>Ator principal:</strong> Atendente<br>
<strong>Pré-condições:</strong></p>
<ul>
<li>
<p>Atendente autenticado</p>
</li>
<li>
<p>Convênio previamente cadastrado no sistema</p>
</li>
</ul>
<h3><strong>Fluxo Principal</strong></h3>
<ol>
<li>
<p>O atendente abre a tela de cadastro.</p>
</li>
<li>
<p>O sistema apresenta a lista de convênios disponíveis.</p>
</li>
<li>
<p>O atendente seleciona um convênio.</p>
</li>
<li>
<p>O atendente salva o cadastro.</p>
</li>
<li>
<p>O sistema exibe mensagem: <strong>"Cadastro realizado com sucesso"</strong>.</p>
</li>
</ol>
<h3><strong>Pós-condição</strong></h3>
<ul>
<li>
<p>O convênio selecionado é associado ao paciente no registro.</p>
</li>
</ul>
</body>
</html>