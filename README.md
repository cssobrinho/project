🏦 Minicube - API Bancária Escalável

Projeto de portfólio focado em arquitetura MVC, segurança e escalabilidade. O objetivo é simular o backend de um banco digital capaz de lidar com múltiplas instâncias e balancemento de carga.

🛠️ Status Atual: Fase 1 (Estrutura e Modelagem)
[x] Definição da arquitetura de pastas.

[ ] Modelagem do Banco de Dados (Usuários, Contas, Transações).

[ ] Inicialização do Servidor Node.js (Express).

[ ] Implementação da Lógica de Negócio (Services).

📐 Decisões de Arquitetura
Pattern: MVC + Service Layer (para isolar a regra de negócio do banco).

Segurança: Proteção contra SQL Injection via ORM/Prepared Statements.

Escalabilidade: API Stateless preparada para ambientes distribuídos.