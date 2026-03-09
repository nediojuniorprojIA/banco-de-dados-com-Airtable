# Construindo Aplicações Visuais com Integração em Plataformas No-Code e Low-Code

## Descrição do Projeto

Este projeto foi desenvolvido para a ONG **Vida Plena**, com foco na organização eficiente de dados relacionados a **eventos, beneficiários e histórico de participação**. O objetivo principal é substituir processos manuais e descentralizados (planilhas e grupos de WhatsApp) por uma solução visual, intuitiva e automatizada, baseada na plataforma **Airtable**.

## Motivação e Desafio

A ONG enfrentava problemas de:
- **Inconsistência e duplicidade de dados**
- **Dificuldade de acesso e atualização de informações**
- **Falta de automação nos processos de comunicação a beneficiários**

## Objetivos do Sistema

### Requisitos Funcionais
- Cadastro e visualização de eventos planejados.
- Registro de beneficiários (nome, idade, contato, região).
- Gestão de múltiplas participações dos beneficiários em diferentes eventos.
- Visualização clara do histórico de participação.
- Automação de notificações por e-mail ou WhatsApp.

### Requisitos Não Funcionais
- Interface amigável, sem necessidade de conhecimento técnico.
- Segurança e controle de acesso.
- Rapidez e clareza na visualização das informações.

## Modelagem Visual do Banco de Dados

Configurado no Airtable em estrutura relacional visual (No-Code):

- **Beneficiários:** Armazena dados pessoais (ID, Nome, Idade, Contato, Região).
- **Eventos:** Inclui informações do evento (ID, Nome, Data, Local, Descrição).
- **Inscrições:** Entidade intermediária que registra a participação dos beneficiários nos eventos, resolvendo a relação muitos-para-muitos.

## Justificativa da Ferramenta

Airtable foi escolhido por:
- Interface visual e fácil aprendizado.
- Rapidez para criar e relacionar tabelas.
- Integração nativa com formulários, automações e APIs (Make/Zapier).
- Adequação ao perfil dos colaboradores da ONG.

## Estrutura Relacional

<img width="3600" height="2025" alt="Projeto UNIFECAF (1)" src="https://github.com/user-attachments/assets/6a27ed33-1472-4cb1-b71b-02cc0896b92c" />

### Link de acesso a estrutura do banco de Dados dentro do Airtable:

https://airtable.com/appECVUFkh1YjRNoO/shr9yK8IoesDq2A6R

### Link de acesso as visualizaqções criadas dentro do Airtable:

https://airtable.com/appECVUFkh1YjRNoO/pagmFjQ6hdG5kB4aN

#### Link de acesso ao formulario de inscrição de beneficiario: 
https://airtable.com/appECVUFkh1YjRNoO/pagUJ6Fhn9tqAbj09/form

#### Link de acesso ao formulario de inscrição nos eventos: 
https://airtable.com/appECVUFkh1YjRNoO/pagIwreneQv8iTY9d/form

## Automções de E-mail criadas para melhorar o fluxo de inscrições

### Automação para envio de e-mail com formulario de inscrição em eventos após inscrição do beneficiario no data base

<img width="1908" height="919" alt="E-mail automaçãoaa" src="https://github.com/user-attachments/assets/7f49aeac-cde4-4a79-a8ef-571278301dfe" />

### Automação para envio de e-mail com o link para acesso as visualizações que é enviado após confirmar a inscrição no evento

<img width="1907" height="920" alt="email de automações eventos" src="https://github.com/user-attachments/assets/dd7c8c42-a258-4e2c-ada3-df9cdba25632" />

**E-mail inscrição confirmada**

<img width="794" height="706" alt="e-mail inscrição" src="https://github.com/user-attachments/assets/53e677be-5cda-4900-8386-412aa1b25a96" />

**E-mail inscrição no evento confirmada**

<img width="791" height="667" alt="E-mail confirmação do evento" src="https://github.com/user-attachments/assets/9aa46509-5914-4343-8dc6-fc6b682cf013" />




## Ética e Segurança

- Coleta de dados essenciais apenas.
- Controle de acesso às informações.
- Não divulgação pública de dados sensíveis.
- Uso das permissões e autenticação do Airtable.

---

## Fluxograma do Processo Automatizado

Este projeto implementa um fluxo completo de automação, desde a importação de dados até a visualização final pelos beneficiários. O fluxograma abaixo detalha cada etapa do processo:

### Etapas do Fluxograma de Automação

1. **Importação de Dados**
   - Planilhas CSV são usadas para alimentar as tabelas de Beneficiários, Eventos e Inscrições.
   - Dados estruturados no Airtable com relacionamentos automáticos.

2. **Organização Visual**
   - Tabelas formatadas para facilitar identificação e navegação.
   - Campos organizados por categoria (pessoal, contato, participação).

3. **Registro de Inscrições**
   - Beneficiários vinculados a múltiplos eventos automaticamente.
   - Histórico mantido com data de inscrição e informações do evento.

4. **Criação de Formulários Automatizados**
   - Formulários integrados ao Airtable para cadastro de beneficiários.
   - Formulários de inscrição em eventos com validação de dados.

5. **Validação de Dados**
   - Verificação automática de informações preenchidas.
   - Garantia de consistência nos registros.

6. **Preparação de Notificações**
   - Dados compilados para envio de e-mails personalizados.
   - Confirmação de inscrição formatada em HTML.

7. **Automação de E-mail**
   - Envio automático de confirmação após inscrição.
   - Link para acesso ao painel de detalhamento do evento.

8. **Envio de Confirmações**
   - E-mail com informações resumidas da inscrição.
   - Confirmação entregue ao beneficiário com instruções.

9. **Visualização de Calendário**
   - Beneficiário acessa calendário visual de eventos.
   - Possibilidade de acompanhar datas e locais.

10. **Detalhamento de Eventos**
    - Painel com informações completas do evento.
    - Horário, local, descrição e dados de participação.

11. **Relatórios e Acompanhamento**
    - Visualizações em lista para enviar e-mail a todos os beneficiários.
    - Integração com outros labeltaos beneficiários e eventos.

---

## Visualizações Criadas no Airtable

### 1. **Visualização de Beneficiários**
- **Descrição:** Lista completa de beneficiários com filtros por região, idade e contato.
- **Funcionalidades:**
  - Busca rápida por nome ou região
  - Ações diretas para enviar e-mail
  - Visualização de histórico de participação
  - Campos personalizáveis por perfil

### 2. **Visualização de Eventos**
- **Descrição:** Tabela e calendário visual dos eventos programados.
- **Funcionalidades:**
  - Lista de eventos com nome, data, local e descrição
  - Vista de calendário para acompanhamento visual
  - Identificação de eventos passados e futuros
  - Contagem automática de inscritos por evento

### 3. **Visualização de Inscrições**
- **Descrição:** Relação automática de participações dos beneficiários.
- **Funcionalidades:**
  - Registro de data de inscrição
  - Vínculo automático entre beneficiário e evento
  - Histórico completo de participação
  - Filtros para acompanhamento por período

### 4. **Painel de Confirmação por E-mail**
- **Descrição:** Após inscrição, beneficiário recebe e-mail com link para painel personalizado.
- **Funcionalidades:**
  - Detalhes completos do evento
  - Informações de inscrição confirmada
  - Link para calendário de acompanhamento
  - Botão para entrar em contato em caso de dúvidas

### 5. **Painel de Acompanhamento de Participação**
- **Descrição:** Visualização integrada do calendário e histórico de participações.
- **Funcionalidades:**
  - Calendário visual com eventos inscritos
  - Histórico detalhado de todas as participações
  - Integração com dados de contato e regionais
  - Acesso facilitado a informações de cada evento

### 6. **Relatórios e Estatísticas**
- **Descrição:** Visualizações analíticas para acompanhamento geral.
- **Funcionalidades:**
  - Contagem de beneficiários por região
  - Eventos com maior participação
  - Histórico de participações por período
  - Gráficos de acompanhamento

---

## Como Utilizar

1. **Importar Dados:** Adicione informações de beneficiários e eventos via planilhas CSV ou formulários integrados.
2. **Gerenciar Inscrições:** Use os formulários para inscrever beneficiários em eventos.
3. **Acompanhar Participações:** Consulte as visualizações para entender o histórico e planejamento.
4. **Enviar Notificações:** Automações enviam e-mails de confirmação e lembretes automaticamente.
5. **Analisar Dados:** Use painéis analíticos para gerar insights sobre participação.

---

## Tecnologias Utilizadas

- **Airtable** - Plataforma No-Code para gerenciamento de dados
- **E-mail** - Notificações automatizadas

---

## Ética e Boas Práticas

Este projeto implementa:
- ✅ Coleta apenas de dados essenciais
- ✅ Controle granular de acesso
- ✅ Proteção de dados sensíveis
- ✅ Conformidade com princípios de privacidade
- ✅ Auditoria de acessos e modificações

---

## Referências

- [Airtable](https://airtable.com) - Plataforma No-Code de banco de dados

---

## Autor

**Desenvolvido por:** nediojuniorprojIA  
**Data:** Março 2026  
**Instituição:** UNIFECAF

---

**Para dúvidas ou sugestões sobre o projeto, entre em contato com o mantenedor.**
