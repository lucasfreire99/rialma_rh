<div align="center">

# ⚡ RIALMA RH

### Central Operacional de Gestão de Pessoas

Painel dark para organizar, registrar e acompanhar as atividades do setor de Recursos Humanos de uma empresa de transmissão de energia elétrica.

![HTML5](https://img.shields.io/badge/HTML5-0A101A?style=for-the-badge&logo=html5&logoColor=A3D65B)
![CSS3](https://img.shields.io/badge/CSS3-0A101A?style=for-the-badge&logo=css3&logoColor=A3D65B)
![JavaScript](https://img.shields.io/badge/JavaScript-0A101A?style=for-the-badge&logo=javascript&logoColor=A3D65B)
![PWA](https://img.shields.io/badge/PWA-instalável-A3D65B?style=for-the-badge&labelColor=0A101A)
![Offline](https://img.shields.io/badge/100%25-offline-38BDF8?style=for-the-badge&labelColor=0A101A)
![Sem backend](https://img.shields.io/badge/sem-backend-FBBF24?style=for-the-badge&labelColor=0A101A)

</div>

---

## Sumário

- [Visão geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Como começar](#-como-começar)
- [Instalar como aplicativo](#-instalar-como-aplicativo-pwa)
- [Relatórios em Excel](#-relatórios-em-excel)
- [Armazenamento e backup](#-armazenamento-e-backup)
- [Identidade visual](#-identidade-visual)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Arquitetura](#-arquitetura)
- [Atalhos](#-atalhos)
- [Limitações conhecidas](#-limitações-conhecidas)
- [Roadmap](#-roadmap)
- [Licença](#-licença)

---

## 🔎 Visão geral

O **RIALMA RH** é uma aplicação web completa e funcional, pensada para a rotina diária do RH: admissões, rescisões, folha, ponto, benefícios, obrigações do FGTS e eSocial, documentação e saúde ocupacional.

Não é um protótipo estático. Todas as telas, botões e filtros funcionam, e os dados ficam salvos no próprio navegador.

| | |
|---|---|
| **Sem servidor** | Abra o `index.html` e use. Não há backend, banco de dados nem conta. |
| **Sem dependências** | HTML, CSS e JavaScript puros. Nenhuma biblioteca externa, nenhum CDN. |
| **Funciona offline** | Inclusive a geração de planilhas Excel. |
| **Instalável** | Pode ser instalado como aplicativo no computador ou no celular. |
| **Responsivo** | Computador, notebook, tablet e smartphone. |

---

## ✨ Funcionalidades

### 📊 Visão geral
- Quatro indicadores: total, em andamento, pendentes e concluídas.
- Distribuição de atividades por departamento, em barras proporcionais.
- Status operacional com **percentual de conclusão** e contagem de atrasadas.
- As cinco atividades mais recentes, com acesso rápido à lista completa.
- Todos os números são calculados em tempo real a partir dos registros. Nada é fixo.

### ✅ Gestão de tarefas
- Cadastrar, editar, consultar, atualizar e excluir atividades.
- Exclusão sempre com confirmação.
- **Troca rápida de status** direto na linha da atividade.
- Busca por descrição ou responsável.
- Filtros por departamento, prioridade, status e prazo (atrasadas, vencem hoje, próximos 7 dias, sem prazo).
- Ordenação por prazo ou por prioridade.
- Atividades atrasadas ganham destaque visual. Uma atividade concluída nunca é considerada atrasada.
- Validação de formulário com mensagens de erro claras.

### 🏢 Departamentos
Uma página filtrada para cada setor, no mesmo padrão visual da gestão de tarefas:

| Departamento | Exemplos de uso |
|---|---|
| **Admissão** | Documentação admissional, cadastro de colaboradores, evento S-2200 |
| **Rescisão** | Avisos prévios, cálculos rescisórios, evento S-2299, requerimentos SD |
| **Folha de pagamento** | Conferência, lançamentos, descontos, adicionais, fechamento |
| **Ponto e frequência** | Cartões de ponto, ajustes, inconsistências, faltas e atrasos |
| **Benefícios** | Inclusões, exclusões, alterações cadastrais, conferências |
| **FGTS e eSocial** | Guias digitais, conferência de eventos, transmissões, obrigações |
| **Documentação** | Contratos, formulários, arquivos de colaboradores, pendências |
| **Saúde e segurança** | Exames admissionais, periódicos e demissionais, ASO, vencimentos |

Esses são apenas exemplos. É possível cadastrar qualquer outra atividade em qualquer departamento.

#### Campos específicos por departamento
Ao criar uma atividade, o formulário mostra os campos do departamento escolhido (campos com `*` são obrigatórios). Eles aparecem nos cartões da atividade, entram na busca e viram colunas nos relatórios Excel.

| Departamento | Campos |
|---|---|
| **Admissão** | Colaborador*, cargo, data de admissão, documentos admissionais, evento S-2200, obra/unidade |
| **Rescisão** | Colaborador*, tipo de rescisão, data do desligamento, aviso prévio, evento S-2299, requerimento SD, valor das verbas |
| **Folha de pagamento** | Competência*, tipo de folha, etapa, nº de colaboradores, valor total |
| **Ponto e frequência** | Colaborador ou setor*, período, tipo de ocorrência, horas, obra/unidade |
| **Benefícios** | Colaborador*, benefício, movimentação, fornecedor/operadora, valor |
| **FGTS e eSocial** | Competência*, obrigação/evento, situação da transmissão, nº do recibo, valor da guia |
| **Documentação** | Colaborador*, tipo de documento, situação, local do arquivo, validade |
| **Saúde e segurança** | Colaborador*, tipo de exame, data do exame, vencimento do ASO, resultado, clínica |

Na página **Gestão de tarefas**, os campos mudam conforme o departamento selecionado no formulário.

### 🕘 Histórico de movimentações
Registro automático e cronológico, com data e horário, de:

- atividade cadastrada;
- atividade editada;
- status alterado;
- atividade concluída;
- atividade excluída;
- backup importado e registros apagados.

### 📥 Relatórios em Excel
Oito relatórios `.xlsx` gerados localmente, com o mesmo tema escuro do sistema. [Veja a lista](#-relatórios-em-excel).

### 💾 Backup e restauração
Exportação e importação em JSON, com validação e confirmação antes de substituir dados.

---

## 🚀 Como começar

### Opção 1 · Abrir direto (mais simples)

1. Baixe ou clone o repositório.
2. Dê dois cliques em `index.html` (Chrome ou Edge recomendados).
3. Pronto. Funciona sem internet.

```bash
git clone https://github.com/SEU-USUARIO/rialma-rh.git
cd rialma-rh
# abra o index.html no navegador
```

### Opção 2 · Servidor local (necessário para instalar como app)

```bash
python -m http.server 8080
# acesse http://localhost:8080
```

### Opção 3 · Publicar no GitHub Pages

1. Envie os arquivos para o repositório.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. Acesse `https://SEU-USUARIO.github.io/rialma-rh/`.

O GitHub Pages usa HTTPS, o que habilita a instalação como aplicativo e o uso offline completo.

> **Primeiro acesso:** o sistema cria 7 atividades de exemplo para demonstrar o funcionamento. Elas só são inseridas quando não existe base salva e nunca sobrescrevem dados existentes.

---

## 📱 Instalar como aplicativo (PWA)

Com o app aberto em HTTPS ou em `localhost`:

1. Clique em **Instalar app** no cabeçalho, ou no ícone de instalação na barra de endereço.
2. Confirme. O RIALMA RH passa a abrir em janela própria, com ícone, e funciona **sem internet**.

No celular, use **Adicionar à tela inicial** no menu do navegador.

O service worker (`sw.js`) guarda os arquivos do app no cache do navegador, e o `manifest.webmanifest` define nome, cores e ícones.

---

## 📈 Relatórios em Excel

Menu **Relatórios (Excel)**. Os arquivos são gerados no próprio dispositivo, sem internet e sem bibliotecas externas, usando um gerador de `.xlsx` escrito para este projeto.

| Relatório | Conteúdo |
|---|---|
| **Todas as atividades** | Lista completa com departamento, responsável, prazo, prioridade, status e situação |
| **Por departamento** | Uma aba para cada um dos 8 departamentos |
| **Atividades atrasadas** | Somente o que passou do prazo e não foi concluído |
| **Pendentes e bloqueadas** | Fila de trabalho que precisa de ação, em duas abas |
| **Urgentes e de alta prioridade** | Atividades críticas ainda não concluídas |
| **Resumo por departamento** | Quantidade por status, total, % de conclusão e atrasadas |
| **Histórico de movimentações** | Registro cronológico com data e horário |
| **Relatório completo** | Resumo, atividades e histórico em um único arquivo |

**Tema das planilhas:** fundo grafite `#111C2B`, linhas alternadas em `#0E1724`, cabeçalho verde `#A3D65B` com texto escuro, bordas `#263548`, texto claro, linha de cabeçalho congelada e filtros automáticos ativos.

Os nomes dos arquivos seguem o padrão `rialma-rh-<relatorio>-AAAA-MM-DD.xlsx`.

---

## 💾 Armazenamento e backup

Os dados ficam no **LocalStorage** do navegador, na chave `rialma_rh_v1`.

> ⚠️ **Os dados são locais.** Não há sincronização entre dispositivos nem entre navegadores. Limpar os dados do navegador apaga os registros. Exporte backups com regularidade.

### Backup

| Ação | Como funciona |
|---|---|
| **Exportar JSON** | Baixa um arquivo `rialma-rh-backup-AAAA-MM-DD.json` e também exibe o conteúdo em uma caixa de texto para copiar |
| **Importar arquivo** | Lê um `.json`, valida a estrutura e pede confirmação antes de substituir |
| **Importar texto colado** | Mesma validação, a partir do conteúdo colado na caixa |
| **Limpar tudo** | Apaga atividades e histórico, com confirmação |

### Modelo de dados

```json
{
  "app": "RIALMA RH",
  "version": 1,
  "exported": "2026-12-05T17:00:00.000Z",
  "seq": 8,
  "tasks": [
    {
      "id": 1,
      "desc": "Conferir documentação admissional",
      "dept": "Admissão",
      "resp": "Ana Souza",
      "created": "2026-12-05",
      "due": "2026-12-07",
      "prio": "Alta",
      "status": "Em andamento",
      "obs": "",
      "extra": { "colab": "Maria Silva", "s2200": "Enviado" }
    }
  ],
  "hist": [
    { "msg": "Atividade cadastrada: #1 ...", "ts": 1780000000000 }
  ]
}
```

| Campo | Valores aceitos |
|---|---|
| `prio` | `Urgente`, `Alta`, `Média`, `Baixa` |
| `status` | `Pendente`, `Em andamento`, `Concluída`, `Bloqueada` |
| `dept` | Um dos 8 departamentos listados acima |

---

## 🎨 Identidade visual

Interface dark inspirada em painéis de monitoramento operacional, com o verde da Rialma representando energia, operação e tecnologia.

| Uso | Cor |
|---|---|
| Fundo principal | `#0A101A` |
| Menu lateral | `#0E1724` |
| Cabeçalho | `#101A29` |
| Cards | `#111C2B` |
| Bordas | `#263548` |
| Verde principal | `#A3D65B` |
| Verde secundário | `#B9E975` |
| Texto principal | `#F1F5F9` |
| Texto secundário | `#91A0B4` |
| Em andamento | `#38BDF8` |
| Pendente | `#FBBF24` |
| Alerta / atrasada | `#FB7185` |

**Prioridades:** Urgente (vermelho), Alta (amarelo), Média (azul), Baixa (cinza).
**Status:** Pendente (amarelo), Em andamento (azul), Concluída (verde), Bloqueada (vermelho).

---

## 🗂 Estrutura do projeto

```text
rialma-rh/
├── index.html              # Aplicação completa (HTML + CSS + JS)
├── sw.js                   # Service worker (cache para uso offline)
├── manifest.webmanifest    # Metadados de instalação (PWA)
├── icon-192.png            # Ícone do app
├── icon-512.png            # Ícone do app
└── README.md
```

---

## 🧩 Arquitetura

O código está organizado em blocos dentro do `index.html`:

```mermaid
flowchart LR
    A[Interface<br/>HTML + CSS] --> B[Roteador<br/>hash da URL]
    B --> C[Views<br/>dashboard · tarefas · histórico · relatórios · backup]
    C --> D[(Estado S<br/>tasks · hist · seq)]
    D <--> E[(LocalStorage<br/>rialma_rh_v1)]
    D --> F[Gerador XLSX<br/>ZIP + XML]
    F --> G[Download .xlsx]
    H[Service Worker] -. cache .-> A
```

| Bloco | Responsabilidade |
|---|---|
| **Constantes e utilitários** | Departamentos, prioridades, status, cores, datas, escape de HTML |
| **Persistência** | Leitura, validação e gravação no LocalStorage, dados iniciais |
| **Navegação** | Menu lateral, rotas por hash (`#visao`, `#tarefas`, `#d-admissao`...) |
| **Dashboard** | Indicadores e barras calculados a partir do estado |
| **Tarefas** | Lista, filtros, ordenação, modais de cadastro, edição e confirmação |
| **Histórico** | Registro e exibição cronológica |
| **Relatórios** | Definições dos 8 relatórios e gerador de `.xlsx` (ZIP sem compressão, CRC32, estilos) |
| **Backup** | Exportação, importação e validação de JSON |

**Decisões de projeto**

- Sem frameworks e sem etapa de build, para o projeto abrir em qualquer lugar.
- Todo texto vindo do usuário passa por escape antes de entrar no HTML.
- Os dados são validados na leitura e na importação. Um backup inválido nunca substitui a base atual.
- Rotas por hash, para funcionar também em `file://`.
- Respeita `prefers-reduced-motion`.

---

## ⌨️ Atalhos

| Tecla | Ação |
|---|---|
| `N` | Nova atividade (fora de campos de texto) |
| `B` | Ocultar ou exibir o menu lateral |
| `Esc` | Fechar o modal aberto |

---

## ⚠️ Limitações conhecidas

- **Dados por navegador:** cada navegador e cada dispositivo tem sua própria base. Para transferir, use o backup JSON.
- **Uso por uma pessoa:** não há login, perfis de acesso nem edição simultânea.
- **Instalação como app exige HTTPS ou `localhost`.** Abrir o arquivo por duplo clique funciona, mas não instala.
- **Em páginas incorporadas** (iframes ou visualizadores), o download de arquivos pode ser bloqueado pelo navegador. Abra o app diretamente.
- **Datas** são armazenadas como texto no padrão `AAAA-MM-DD` e exibidas em `DD/MM/AAAA`. Nos relatórios Excel aparecem como texto.

---

## 🛣 Roadmap

- [ ] Impressão e exportação em PDF
- [ ] Gráficos de evolução mensal
- [ ] Lembretes de prazos próximos
- [ ] Anexos e campos personalizados por departamento
- [ ] Datas reais (formato de data) nos relatórios Excel
- [ ] Sincronização opcional entre dispositivos

Sugestões são bem-vindas. Abra uma *issue*.

---

## 🤝 Contribuindo

1. Faça um fork do projeto.
2. Crie uma branch: `git checkout -b minha-melhoria`.
3. Faça commit das alterações: `git commit -m "Descreve a melhoria"`.
4. Envie a branch: `git push origin minha-melhoria`.
5. Abra um *pull request*.

---

## 📄 Licença

Defina a licença do projeto antes de publicar. Se o código for de uso interno, indique isso aqui. Para uma licença aberta, adicione um arquivo `LICENSE` (por exemplo, MIT).

---

<div align="center">

**RIALMA RH** · Gestão de Pessoas · Central Operacional

Feito para a rotina do RH.

</div>
