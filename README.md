# Platform-Course · LMS corporativo

> Plataforma de cursos e capacitação interna (Learning Management System) · **em desenvolvimento**
>
> Este repositório é a vitrine pública do projeto. O código-fonte fica em um repositório privado e posso apresentá-lo em uma avaliação técnica.

![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat&logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat&logo=webrtc&logoColor=white)

## Sobre

Plataforma para centralizar a capacitação de uma organização: trilhas de cursos globais ou por setor, aulas em vídeo, PDF, texto e questionário, acompanhamento de desempenho pela chefia, certificados e transmissões ao vivo. Foi pensada para rodar em servidor próprio e funcionar bem em máquinas antigas.

## Funcionalidades

- **Construtor de trilhas:** cursos globais ou setoriais, com módulos e aulas reordenados por arrastar e soltar (inclusive entre módulos) e pré-visualização como aluno.
- **Aulas variadas:** vídeo e PDF por upload ou link de nuvem, artigos com editor rico e questionários com cálculo automático de duração.
- **Retenção e intervenção:** questionários com nota mínima e limite de tentativas; o aluno que esgota as tentativas vai para uma fila em que a chefia libera uma nova tentativa.
- **Sala de aula do aluno:** player, caderno de anotações por aula salvo automaticamente e fórum de dúvidas com respostas dos instrutores.
- **Certificados:** solicitação ao concluir a trilha e homologação em uma central de emissões.
- **Transmissões ao vivo:** estúdio próprio em WebRTC ou link externo (YouTube, Vimeo, HLS), com chat, perguntas, enquetes, gravação e conversão da live em aula.
- **Painel gerencial:** gráficos de retenção e gargalos por setor, comunicados e trilha de auditoria.
- **Portal público e biblioteca digital:** landing page editável pelo painel, páginas institucionais e acervo de materiais.
- **Planejamento:** cronogramas, checklists e mapas mentais pessoais e setoriais.
- **Acesso e segurança:** cadastro com aprovação, cargos e permissões (Spatie), matriz de acesso por setor em formato kanban e autenticação em dois fatores (TOTP).
- **PWA com notificações push** e busca com Laravel Scout.

## Arquitetura

- **Monólito modular** com `nwidart/laravel-modules`, dividido em 7 módulos: Core, Learning, Media, Reporting, Portal, Planning e Broadcast, com regras de dependência entre eles.
- **Processamento de mídia com Strategy Pattern** (vídeo, PDF e imagem) e filas assíncronas.
- **Decisões registradas em ADRs:** monólito modular, servidor único com escala vertical, estúdio WebRTC em malha com servidor TURN próprio, deploy com releases atômicas, migrações expand/contract e análise estática com baseline.

## Stack

| Camada | Tecnologias |
| :--- | :--- |
| Back-end | PHP 8.3+, Laravel 13, Laravel Reverb, Laravel Scout, Spatie Permission, Intervention Image, Web Push |
| Front-end | React 19, TypeScript, Inertia.js, Tailwind CSS 4, dnd-kit, Tiptap, Recharts, React Flow |
| Dados | MySQL 8 (dados, filas e sessões) |
| Qualidade | PHPUnit (mais de 300 testes automatizados), Larastan, Laravel Pint, CI e CD no GitHub Actions |

## Telas

_Em breve._

---

**Luiz Fernando** · [LinkedIn](https://www.linkedin.com/in/luiz-fernando-ssj16/) · [Portfólio](https://portfolio-luizssj21.vercel.app/)
