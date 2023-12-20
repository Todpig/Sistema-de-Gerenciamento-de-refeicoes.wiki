### Caso de Uso: Solicitar Refeição.

**Descrição:**
O estudante necessita estar logado ao sistema para realizar as solicitações de refeições.

**Ator Primário:**
Alunos

**Atores Secundários:**
Coordenador

**Precondições:**
O usuário deve realizar o login no sistema.

**Fluxo Principal:**
1. O usuário é redirecionado para a página do SUAP.
2. O mesmo realiza o Login com suas credenciais.
3. Retorna a página Home da aplicação.
4. Navega para a página de solicitação.
5. Realiza a solicitação.

**Fluxo Alternativo (Erro de Login)**
- Retorna para a página Home.
- Refaz o passo a passo de Login.

**Tratamento de Exceções:**
O aluno não poderá fazer mais do que 2 solicitações ao dia, ou seja, uma refeição de cada tipo.
Ao tentar realizar um número maior que o permitido, apresentará um erro.

---

### Caso de Uso: Manter o aluno.

**Descrição:**
O Coordenador manterá o cadastro do aluno, ou seja, será responsável pela gestão e controle dos mesmos.

**Ator Primário:**
Coordenador

**Atores Secundários:**
aluno

**Precondições:**
O coordenador necessita estar logado no sistema através do SUAP.

**Fluxo Principal:**
Gestão e controle dos cozinheiros.

**Fluxo Alternativo (Erro de página)**

**Tratamento de Exceções:**
O coordenador terá total acesso ao sistema (mas não terá o título de super usuário), para assim manter a gestão dos mesmos.

---

### Caso de Uso: Avaliar solicitação

**Descrição:**
O coordenador necessita estar logado ao sistema para avaliar as refeições solicitadas.

**Ator Primário:**
Coordenador

**Atores Secundários:**
Alunos

**Precondições:**
O coordenador deve estar logado no sistema.

**Fluxo Principal:**
1. O coordenador vai ter que fazer o login via SUAP.
2. Ao acessar, ele vai à página de solicitações.
3. Ao acessar a página, ele vai ver os alunos solicitantes e suas justificativas.
4. Avaliando individualmente, podendo aprovar ou rejeitar as solicitações.
5. É enviado um email para o aluno contendo as informações sobre a avaliação. 

**Fluxo Alternativo (Erro de Login)**
- Retorna para a página Home.
- Refaz o passo a passo de Login.

**Tratamento de Exceções:**
O aluno não poderá fazer mais do que 2 solicitações ao dia, ou seja, uma refeição de cada tipo.

---

### Caso de Uso: Conferir o cardápio do dia.

**Descrição:**
O aluno não precisa necessariamente estar logado ao sistema para conferir o cardápio do dia.

**Ator Primário:**
Aluno

**Atores Secundários:**
Coordenador

**Precondições:**
O aluno não precisa estar logado para conferir o cardápio.

**Fluxo Principal:**
1. O aluno pode acessar a página para conferir o cardápio.
2. Ele vai ter a opção de curtir o cardápio do dia como forma de feedback, para saber as refeições mais curtidas.
3. Caso o mesmo se interesse pela refeição, será necessário fazer o login para solicitar.
4. Ao fazer o login e realizar os procedimentos necessários, o aluno deve aguardar o coordenador avaliar.

**Fluxo Alternativo (Erro de Login)**
- Retorna para a página Home.
- Refaz o passo

---

### Caso de Uso: Manter o Aluno.

**Descrição:**
O Coordenador manterá o cadastro do aluno, ou seja, será responsável pela gestão e controle dos mesmos.

**Ator Primário:**
Coordenador

**Atores Secundários:**
Cozinheiro

**Precondições:**
O coordenador necessita estar logado no sistema através do SUAP.

**Fluxo Principal:**
Gestão e controle dos alunos.

**Fluxo Alternativo (Erro de página)**

**Tratamento de Exceções:**
O coordenador terá total acesso ao sistema (mas não terá o título de super usuário), para assim manter a gestão dos mesmos.

---

### Caso de Uso: Cadastrar Refeição.

**Descrição:**
O cozinheiro necessita estar logado ao sistema para realizar o cadastro das refeições.

**Ator Primário:**
Cozinheiro

**Atores Secundários:**
Alunos

**Precondições:**
O usuário deve realizar o login no sistema.

**Fluxo Principal:**
1. O usuário é redirecionado para a página do SUAP.
2. O mesmo realiza o Login com suas credenciais.
3. Retorna a página Home da aplicação.
4. Navega para a página de cadastro das refeições.
5. Realiza o cadastro.

**Fluxo Alternativo (Erro de Login)**
- Retorna para a página Home.
- Refaz o passo a passo de Login.
- Em caso de erro no formulário, será exibida a mensagem de erro.

**Tratamento de Exceções:**
O cozinheiro poderá cadastrar quantas refeições quiser, porém será obrigatório preencher todos os campos do formulário de cadastro da refeição.

---

### Caso de Uso: Selecionar prato do dia.

**Descrição:**
O cozinheiro necessita estar logado ao sistema para selecionar o prato do dia.

**Ator Primário:**
Cozinheiro

**Atores Secundários:**
Alunos

**Precondições:**
O usuário deve realizar o login no sistema.

**Fluxo Principal:**
1. O usuário é redirecionado para a página do SUAP.
2. O mesmo realiza o Login com suas credenciais.
3. Retorna a página Home da aplicação.
4. Navega para a página de escolha das refeições.
5. Realiza a escolha.

**Fluxo Alternativo (Erro de Login)**
- Retorna para a página Home.
- Refaz o passo a passo de Login.
- Em caso de erro na troca da refeição do dia, será exibida a mensagem de erro.

**Tratamento de Exceções:**
O cozinheiro poderá selecionar uma refeição de cada tipo para o dia, ou seja, uma para o almoço e outra para o jantar.

---

### Caso de Uso: Conferir Solicitações de Refeição.

**Descrição:**
O aluno, após realizar solicitações de refeições, deseja conferir o status e detalhes das suas solicitações.

**Ator Primário:**
Aluno

**Atores Secundários:**
Coordenador

**Precondições:**
O aluno deve estar logado no sistema.

**Fluxo Principal:**
1. O aluno acessa a página de solicitações no sistema.
2. Visualiza a lista de suas solicitações anteriores.
3. Cada solicitação exibe informações detalhadas, como data, tipo de refeição solicitada e status atual.
4. Pode ver se a solicitação foi aprovada, rejeitada ou está pendente de avaliação pelo coordenador.
5. Tem a opção de cancelar solicitações pendentes.

**Fluxo Alternativo (Nenhuma Solicitação):**
- Se não houver solicitações anteriores, uma mensagem informando a ausência de solicitações é exibida.

**Tratamento de Exceções:**
- Caso ocorra algum erro ao tentar visualizar as solicitações, uma mensagem de erro é exibida.

