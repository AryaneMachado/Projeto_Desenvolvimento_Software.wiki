# 🏗️ Arquitetura do Sistema

Nesta seção, detalhamos a estrutura lógica do banco de dados e das classes.

## 📊 Diagramas

<img width="665" height="610" alt="image" src="https://github.com/user-attachments/assets/4711a543-06d7-40e0-8e35-ca5759842c80" />

## 📑 Regras de Negócio Técnicas
1. **Entidade Usuario:** Deve validar o formato de CPF antes da persistência.
2. **Entidade Veiculo:** Possui um campo `ooleano`chamado `isponivel` Se `alse` o veículo não pode ser vinculado a novos aluguéis.
3. **Entidade Aluguel:** Relaciona-se com Usuario e Veiculo através de Chaves Estrangeiras (FK).