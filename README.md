# 🥗 Nutrição - Sistema de Gestão de Pacientes

Sistema web para nutricionistas gerenciarem seus pacientes, com cálculo automático de IMC, filtros avançados, tema claro/escuro e remoção de registros.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)
- [Como Executar](#-como-executar)
- [Uso](#-uso)
- [API Externa](#-api-externa)
- [Responsividade](#-responsividade)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

Aplicação front-end desenvolvida em **HTML5, CSS3 e JavaScript puro (Vanilla JS)** para auxiliar nutricionistas no cadastro e acompanhamento de pacientes. O sistema permite adicionar pacientes, calcular o IMC automaticamente, filtrar por nome/peso/IMC, alternar entre tema claro e escuro, e remover registros individualmente ou por duplo clique.

---

## ✨ Funcionalidades

### 👥 Gestão de Pacientes
- ✅ Cadastro de novos pacientes (nome, peso, altura, % de gordura)
- ✅ Cálculo automático de IMC
- ✅ Validação de dados (peso entre 0 e 1000 kg, altura entre 0 e 3 m)
- ✅ Exibição de mensagens de erro claras
- ✅ Remoção individual via botão 🗑
- ✅ Remoção por duplo clique na linha
- ✅ Animação de fade-out ao remover

### 🔍 Filtros Avançados
- 🔎 Filtro por **nome** (busca parcial, case-insensitive)
- ⚖️ Filtro por **peso mínimo e máximo**
- 📊 Filtro por **IMC mínimo e máximo**
- 🗑️ Botão para limpar todos os filtros
- 📈 Contador dinâmico: *"Mostrando X de Y paciente(s)"*

### 🌓 Temas
- ☀️ Tema Claro (padrão)
- 🌙 Tema Escuro
- 💾 Persistência do tema via `localStorage`
- 🔄 Alternância dinâmica com atualização de texto do botão

### 📱 Responsividade
- Layout adaptável para **desktop, tablet e celular**
- Tabela com rolagem horizontal em telas pequenas
- Breakpoints em `768px`, `480px` e `380px`

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Descrição |
|------------|-----------|
| **HTML5** | Estrutura semântica |
| **CSS3** | Estilização, temas e responsividade |
| **JavaScript (ES6+)** | Lógica da aplicação |
| **XMLHttpRequest** | Requisições assíncronas (AJAX) |
| **localStorage** | Persistência do tema |
| **GitHub Raw** | API externa de pacientes |

---

## 📁 Estrutura de Arquivos
