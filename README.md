Projeto exemplo: CRUD Usuários
Stack:
- Backend: Java Spring Boot (Maven)
- Banco: MySQL
- Frontend: HTML + fetch

Instruções rápidas:
1) Importe o banco:
   mysql -u root -p < init_db.sql

2) Backend:
   - Abra a pasta backend/ no IntelliJ ou VS Code
   - Ajuste application.properties para o seu usuário/senha do MySQL
   - Rode com: mvn spring-boot:run

3) Frontend:
   - Abra frontend/index.html no navegador
   - O backend deve estar rodando em http://localhost:8080

Conteúdo:
- init_db.sql
- backend/ (projeto Maven)
- frontend/index.html
