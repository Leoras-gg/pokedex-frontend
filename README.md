# Pokédex Frontend

Frontend da **Pokédex Interativa**, desenvolvido em **React**, responsável pela interface do usuário, filtros, autenticação visual, favoritos e visualização detalhada de Pokémons.

Este projeto consome uma **API própria (backend)** e também a **PokeAPI (serviço externo)** para obtenção de dados complementares.

> Projeto desenvolvido **exclusivamente para fins educacionais e avaliação técnica**.

---

## 📌 Visão Geral

- SPA (Single Page Application)
- Comunicação via API REST
- Autenticação baseada em JWT
- Interface responsiva
- Experiência interativa (modais, filtros, áudio)

---

## 🧩 Arquitetura (Frontend)

```
┌──────────────────────────┐
│        React App         │
│   (Vite + Components)    │
└───────────┬──────────────┘
            │
            │ fetch / HTTP (JSON)
            ▼
┌──────────────────────────┐
│      Backend API         │
│  Node.js + Express       │
└───────────┬──────────────┘
            │
            ▼
┌──────────────────────────┐
│        MongoDB           │
└──────────────────────────┘

┌──────────────────────────┐
│        PokeAPI           │
│   (API externa pública)  │
└──────────────────────────┘
```

---

## 🛠 Tecnologias Utilizadas

- **React**
- **Vite**
- **JavaScript (ES Modules)**
- **React Hooks**
- **Fetch API**
- **CSS puro**
- **LocalStorage**

---

## 📁 Estrutura do Projeto

```
src/
├── assets/
├── components/
├── hooks/
├── pages/
├── services/
├── styles/
├── utils/
├── App.jsx
└── main.jsx
```

---

## 🌐 Integrações Externas

### Backend Próprio
- API REST em Node.js
- Autenticação JWT
- Favoritos persistidos em banco

### PokeAPI
- https://pokeapi.co/
- API pública utilizada para dados complementares
- Não desenvolvida pelo autor

---

## 🚀 Deploy

- **Frontend:** Vercel
- **Backend:** Render

---

## ▶️ Execução Local

```bash
npm install
npm run dev
```

Acesse:
```
http://localhost:5173
```

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT**, exclusivamente para fins educacionais.

---

## 👤 Autor

Desenvolvido por **Leandro Horas**  
Projeto criado para estudo, aprendizado e avaliação técnica.
