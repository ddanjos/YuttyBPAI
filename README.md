<h1><strong>Yutty BPAI</strong></h1>

<p>Utilitário para organizar, validar e ajustar arquivos de produção ambulatorial conforme o padrão do <strong>BPA Individualizado (BPA-I)</strong> (layout vigente de 351 posições de dados + CRLF, codificação Windows-1252).</p>

<hr>
<h4>Manual usado 07-2026, disponível no repositório para análises.</h4>

<h2>Visão Geral do Sistema</h2>

<h3>1. Agrupamento por CNS / Reorganização de Folhas e Linhas</h3>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Agrupamento por CNS</strong>
      <ul>
        <li>Identifica e separa registros pelo CNS do profissional.</li>
        <li>Cada profissional é tratado de forma independente.</li>
        <li>Mantém consistência estrutural e reordena conforme o modo configurado.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Reorganização de Folhas e Linhas</strong>
      <ul>
        <li>Folhas numeradas de 1 a 999 por profissional.</li>
        <li>Até 99 linhas por folha.</li>
        <li>Criação automática de novas folhas quando necessário.</li>
        <li>Processamento aplicado a todos os profissionais.</li>
      </ul>
    </td>
  </tr>
</table>

<hr>

<h3>2. Reenumeração Estruturada / Normalização de Caracteres</h3>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Reenumeração Estruturada</strong>
      <ul>
        <li>Folhas (<code>FLH</code>) e sequências (<code>SEQ</code>) renumeradas a partir de 1 para cada profissional.</li>
        <li>Atualização de contagens e campos de controle no cabeçalho <code>01#BPA#</code>.</li>
        <li>Layout final padronizado em 351 posições por linha de dados + CRLF.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Normalização de Caracteres</strong>
      <ul>
        <li>Remoção completa de acentos (“ação” → “acao”).</li>
        <li>Substituição de símbolos e caracteres não permitidos por espaço.</li>
        <li>Padronização de linhas curtas ou excedentes para o tamanho fixo do layout.</li>
      </ul>
    </td>
  </tr>
</table>

<hr>

<h3>3. Análise Prévia, Logs e Saída Padronizada</h3>

<ul>
  <li>Leitura rápida antes do processamento com detecção de cabeçalho, competência (<code>MM/AAAA</code>), total de linhas e linhas fora de 351 posições.</li>
  <li>Geração de arquivo de saída organizado, log detalhado (<code>.organizador.log</code>) e log na interface.</li>
  <li>Ações rápidas para abrir a pasta de saída, salvar cópia (“Salvar como…”) e gerenciar pendências.</li>
</ul>

<hr>

<h2>Novas Funcionalidades</h2>

<h3>Preenchimento Automático de CPF e Relatório de Pendências</h3>

<ul>
  <li>Consulta no banco Oracle quais procedimentos exigem CPF na competência informada no cabeçalho.</li>
  <li>Busca o CPF do paciente pelo <strong>CNS</strong> (com opção de limpar o CNS ao preencher o CPF, mantendo apenas um identificador conforme o manual do BPA-I).</li>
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
  <li>Permite pesquisar pacientes no arquivo por <strong>Nome</strong>, <strong>CPF</strong> ou <strong>CNS</strong>.</li>
  <li>Remove todas as linhas correspondentes ao paciente selecionado mediante confirmação.</li>
  <li>Renumera automaticamente <code>FLH</code> e <code>SEQ</code> e atualiza linhas, folhas e campo de controle no cabeçalho.</li>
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
      <p>Se a variável não estiver definida ou estiver vazia, o sistema exibe o aviso na tela inicial e encerra a execução.</p>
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
