# 👤 Cadastro de Usuários

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/CustomTkinter-527866?style=for-the-badge)

## 📋 Sobre o projeto

O **Cadastro de Usuários** é um projeto didático em Python que demonstra registro e login em uma aplicação desktop.

### Como funciona na prática

1. Na janela, informe um nome de usuário e uma senha de exemplo. O cadastro valida campos vazios e informa se o nome já existe.
2. Ao entrar, o aplicativo compara as credenciais com as salvas e mostra o resultado na própria janela. Os registros permanecem disponíveis entre execuções.

### Como o projeto é construído

O CustomTkinter compõe a interface e a lógica de cadastro fica em um módulo separado. O protótipo grava as credenciais em texto simples no arquivo local `usuarios.txt`. Use dados de demonstração.

## ✨ Funcionalidades

- Cadastro de novos usuários
- Login de usuários existentes
- Interface gráfica moderna
- Persistência local das credenciais de demonstração

## 🚀 Como executar

1. Certifique-se de ter o Python 3 instalado em seu computador.
2. Instale a biblioteca necessária:
   ```pwsh
   pip install customtkinter
   ```
3. Execute o arquivo `sistema_login.py`:
   ```pwsh
   python sistema_login.py
   ```
4. Utilize a interface para cadastrar ou acessar sua conta.

## 📦 Requisitos

- Python 3.x
- customtkinter

## 🗂️ Estrutura do projeto

```text
Cadastro-de-usuario/
├── sistema_login.py  # Carrega os cadastros, valida o login e inicia a interface
├── janela_login.py   # Define a janela e os campos de cadastro e login
├── usuarios.txt      # Armazena os cadastros de demonstração gerados localmente
└── README.md         # Documentação do projeto
```

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)

## 📄 Licença

Este projeto está sob a licença MIT.
