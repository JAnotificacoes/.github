# JANotifica

Sistema de notificação de faltas escolares via WhatsApp.
Automatiza a comunicação entre a escola e os responsáveis pelos alunos faltantes.

## Repositórios

- [**JANotificacoes-backend**](https://github.com/JAnotificacoes/JANotificacoes-backend) — API REST (FastAPI + Supabase)
- [**JANotificacoes-frontend**](https://github.com/JAnotificacoes/JANotificacoes-frontend) — Painel da coordenação (Next.js)

## Stack

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="60" height="60" alt="Python"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" width="60" height="60" alt="FastAPI"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nextjs/nextjs-original.svg" width="60" height="60" alt="Next.js"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="60" height="60" alt="PostgreSQL"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="60" height="60" alt="Docker"/>
</div>

## Como funciona

1. A secretaria preenche a planilha de presença no Google Sheets
2. O backend escaneia a planilha e identifica alunos faltantes
3. A coordenação revisa e dispara notificações via WhatsApp
4. Cada envio fica registrado no histórico

---

<p align="center">
  Desenvolvido por <a href="https://github.com/Breno-V">Breno Valentim</a>
</p>
