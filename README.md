# Não decore, aprenda. — Walteann Costa

> Catálogo prático de padrões, arquitetura e boas práticas para Engenharia de Software.

🔗 **Acessar o Hub Oficial:** [https://nao-decore-aprenda.vercel.app/](https://nao-decore-aprenda.vercel.app/)

## 🚀 Sobre o Projeto
Este é o repositório centralizado de posts técnicos em formato de carrossel. O design segue o estilo inconfundível de um **Terminal macOS escuro**, com foco 100% no código e zero enrolação.

O projeto foi construído para combater a "decoreba" de jargões corporativos em tecnologia, substituindo teoria pesada pelo entendimento visual através da resolução de cenários práticos ("❌ Errado vs ✅ Certo"). 

Ele hoje comporta tópicos desde Frontend (Angular, React, CSS) até bases agnósticas de Engenharia de Software como **Clean Code, Arquitetura, Performance e Ferramentas**.

## 🛠️ Aspectos Técnicos e Design
* **Puro Sangue:** HTML + Vanilla CSS para máxima flexibilidade sem depender de frameworks como Tailwind ou Bootstrap que engessariam o layout.
* **Exportação PDF Native:** Uso intensivo de regras CSS puras de `@media print` garantindo que o Chrome/Firefox exporte PDFs mantendo 100% das cores e efeitos de luz/sombras de fundo (essencial para LinkedIn Carousels).
* **SEO e Fallbacks de Metadados:** Estrutura otimizada para crawlers e preview do LinkedIn/WhatsApp por meio de indexação OG Tags automáticas geradas no Vercel.

## 📂 Estrutura e Rotas
- `index.html`: O Hub Central onde todos os links moram, com filtro JavaScript no front pelo catálogo.
- `viewer.html`: Uma casca flexível responsável por ler queries da URL (ex: `?post=xyz`) e embarcar os slides de maneira fluída mantendo opções de Exportar e Compartilhamento.
- `/posts/*`: Todo o ecossistema de trilhas e aulas HTML puras separados por sub-diretórios.

---

*Feito de Dev para Devs.* 💻
