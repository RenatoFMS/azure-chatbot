# 📚 Chat Interativo com PDFs usando Azure OpenAI

## 🔎 Visão Geral
Este projeto demonstra como criar um **chat inteligente** capaz de responder perguntas com base em documentos PDF.  
A solução utiliza **Azure OpenAI Service** em conjunto com **Azure Cognitive Search**, permitindo indexar os PDFs e gerar respostas contextuais fundamentadas no conteúdo carregado.

---

## 🎯 Objetivos
- Carregar arquivos PDF relevantes para estudo ou pesquisa.  
- Indexar os documentos usando **busca vetorial**.  
- Utilizar IA generativa para responder perguntas com base nos PDFs.  
- Criar um chat interativo para explorar os conteúdos.  

---

## 🏗️ Arquitetura da Solução
Fluxo principal:

PDFs → Azure Blob Storage → Azure Cognitive Search → Azure OpenAI → Chat Playground


- **Blob Storage**: armazenamento dos PDFs.  
- **Cognitive Search**: indexação e busca vetorial.  
- **OpenAI (GPT‑4)**: geração de respostas contextuais.  
- **Chat Playground**: interface para interação.  

---

## ⚙️ Passo a Passo
1. Criar recursos no Azure:
   - Azure OpenAI Service  
   - Azure Cognitive Search  
   - Storage Account  
2. Subir PDFs para o Blob Storage.  
3. Configurar o **Indexador** no Cognitive Search para processar os PDFs.  
4. Conectar o índice ao **Chat Playground** no Azure AI Studio.  
5. Fazer perguntas e obter respostas baseadas nos documentos.  

---

## 📸 Demonstração
<img width="1320" height="814" alt="image" src="https://github.com/user-attachments/assets/f668daa9-06bf-4cb7-828e-1ade875ffa32" />



> O modelo resumiu dois PDFs carregados, destacando pontos sobre IA generativa em testes de software e métodos quânticos.

---


