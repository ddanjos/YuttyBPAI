<h1><strong>Yutty BPAI</strong></h1>

<p>Utilitário para organizar, validar e ajustar arquivos de produção ambulatorial do SUS/SIA em modo puro ou <strong>híbrido (BPA-I + BPA-C)</strong>, com codificação Windows-1252 e terminação CRLF.</p>

<hr>
<h4>Manual usado 07-2026, disponível no repositório para análises.</h4>
<p>
  <img src="https://img.shields.io/badge/%C3%BAltima%20atualiza%C3%A7%C3%A3o-09%2F12%2F2026-2ea44f?style=for-the-badge" alt="Última atualização: 09/12/2026" />
</p>
<h2>Visão Geral do Sistema</h2>

<h3>1. Processamento Híbrido (BPA-I e BPA-C) e Reorganização de Folhas</h3>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>BPA-I (<code>03</code>) e BPA-C (<code>02</code>)</strong>
      <ul>
        <li>Suporta arquivos puros de BPA-I, puros de BPA-C ou híbridos com linhas <code>02</code> e <code>03</code> mescladas.</li>
        <li>Linhas <code>03</code> continuam agrupadas pelo CNS do profissional (até 99 linhas por folha, 351 posições de dados).</li>
        <li>Linhas <code>02</code> mantêm a ordem de chegada (sem agrupamento por ora, até 20 linhas por folha, 48 posições de dados).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Folhas, Sequências e Cabeçalho</strong>
      <ul>
        <li>Folhas (<code>FLH</code>) numeradas de 1 a 999, respeitando o limite de sequência de cada tipo (<code>[01..20]</code> no BPA-C e <code>[01..99]</code> no BPA-I).</li>
        <li>Total de linhas (<code>cbc-lin</code>), total de folhas (<code>cbc-flh</code>) e campo de controle (<code>cbc-smt-vrf</code>) calculados sobre todas as linhas finais gravadas.</li>
        <li>Fórmula de controle (<code>[1111..2221]</code>): <code>((soma(procedimento + quantidade) % 1111) + 1111)</code>.</li>
      </ul>
    </td>
  </tr>
</table>

<hr>

<h3>2. Normalização de Caracteres / Análise Prévia e Saída</h3>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Normalização por Tipo de Linha</strong>
      <ul>
        <li>Remoção completa de acentos (“ação” → “acao”) e substituição de caracteres não permitidos por espaço.</li>
        <li>Ajuste automático do tamanho da linha conforme o tipo identificado (48 posições para BPA-C e 351 posições para BPA-I).</li>
        <li>Preservação da codificação Windows-1252 e quebra de linha <code>CRLF</code>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Análise Prévia, Logs e Saída</strong>
      <ul>
        <li>Leitura prévia com detecção de cabeçalho, competência (<code>MM/AAAA</code>), contagem de linhas e verificação de tamanhos por tipo.</li>
        <li>Geração de arquivo de saída organizado, log detalhado (<code>.organizador.log</code>) e log na interface.</li>
        <li>Ações rápidas para abrir a pasta de saída, salvar cópia (“Salvar como…”) e gerenciar pendências.</li>
      </ul>
    </td>
  </tr>
</table>

<hr>

<h2>Funcionalidades Principais</h2>

<h3>Preenchimento Automático de CPF e Relatório de Pendências (BPA-I)</h3>

<ul>
  <li>Aplica-se exclusivamente às linhas de <strong>BPA-I (<code>03</code>)</strong>, sem alterar registros consolidados de BPA-C (<code>02</code>).</li>
  <li>Consulta no banco Oracle quais procedimentos exigem CPF na competência informada no cabeçalho.</li>
  <li>Busca o CPF do paciente pelo <strong>CNS</strong> (com opção de limpar o CNS ao preencher o CPF, mantendo apenas um documento identificador).</li>
  <li><strong>Fallback cadastral:</strong> quando não há CNS nem CPF em procedimento que exige CPF, busca por nome normalizado, data de nascimento, CEP e/ou telefone.</li>
  <li>Gera automaticamente o arquivo <code>.pendencias-cpf.csv</code> com casos não resolvidos, múltiplos CPFs, CPF inválido, sem documento ou CNS inválido.</li>
</ul>

<h3>Correção Cadastral em Lote (Gerenciador de Pendências)</h3>

<ul>
  <li>Janela dedicada para visualizar as pendências carregadas do CSV e copiar dados originais com facilidade.</li>
  <li>Permite informar <strong>Novo Nome</strong>, <strong>Nova Data de Nascimento</strong> (<code>DD/MM/AAAA</code>, convertida para <code>AAAAMMDD</code>), <strong>Novo CEP</strong> e <strong>CPF Correto</strong>.</li>
  <li>Aplica as alterações nas linhas do paciente no arquivo de saída e remove o item da lista de pendências ao concluir.</li>
</ul>

<h3>Localizar e Excluir Registros de Paciente</h3>

<ul>
  <li>Pesquisa pacientes (linhas <code>03</code>) no arquivo por <strong>Nome</strong>, <strong>CPF</strong> ou <strong>CNS</strong>.</li>
  <li>Remove todas as linhas correspondentes ao paciente selecionado mediante confirmação, mantendo linhas <code>02</code> intactas em arquivos híbridos.</li>
  <li>Renumera automaticamente <code>FLH</code> e <code>SEQ</code> dos profissionais afetados e recalcula linhas, folhas e campo de controle no cabeçalho.</li>
</ul>

<hr>

<h2>Configuração e Variáveis de Ambiente</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Variável de Ambiente Obrigatória (Oracle)</strong>
      <p>Na inicialização, o aplicativo lê a string de conexão Oracle em:</p>
      <ul>
        <li><code>YUTTY_BPAI_MASTERS</code></li>
      </ul>
      <p>Se a variável não estiver definida ou estiver vazia, o sistema exibe o aviso na tela inicial e encerra a execução (salvo em modo de desenvolvimento).</p>
    </td>
    <td width="50%" valign="top">
      <strong>Pastas e <code>config.json</code></strong>
      <ul>
        <li>Gerencia as pastas de <strong>entrada</strong>, <strong>saída</strong> e <strong>temporária</strong> via interface ou <code>config.json</code>.</li>
        <li>Suporta seleção por diálogo (<code>Ctrl+O</code>) ou arrastar e soltar na janela principal.</li>
      </ul>
    </td>
  </tr>
</table>

<hr>

<h2>Requisitos do Sistema</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Requisitos Mínimos</strong>
      <ul>
        <li>Windows 10 ou 11 (64 bits)</li>
        <li>Acesso à rede/banco Oracle configurado na variável <code>YUTTY_BPAI_MASTERS</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Conectividade (Firewall)</strong>
      <p>O sistema precisa acessar:</p>
      <ul>
        <li>https://github.com/ddanjos/YuttyBPAI</li>
        <li>https://raw.githubusercontent.com/ddanjos/YuttyBPAI/refs/heads/main/appcast.json</li>
        <li>Servidor de banco de dados Oracle configurado em <code>YUTTY_BPAI_MASTERS</code></li>
      </ul>
    </td>
  </tr>
</table>

<hr>

<h2>Status do Projeto</h2>
<p>Em desenvolvimento ativo, com atualizações contínuas.</p>

<hr>

<h2>Contato</h2>
<p>Para dúvidas, sugestões ou relatos de problemas, abra uma <strong>issue</strong> no repositório.</p>
