### **1. "Eu estudei para a prova e fiz todos os exercícios."**

- **Proposições:**
- P: Eu estudei para a prova.
- Q: Fiz todos os exercícios.
- **Representação Lógica:** P ^ Q
- **Tabela-Verdade:** (O conectivo **E** só é verdadeiro se ambos forem verdadeiros)

| P | Q | P ^ Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **F** |
| F | V | **F** |
| F | F | **F** |

### **2. "Eu vou ao cinema ou fico em casa assistindo séries."**

- **Proposições:**
- P: Eu vou ao cinema.
- Q: Fico em casa assistindo séries.
- **Representação Lógica:** P OU Q
- **Tabela-Verdade:** (O conectivo **OU** só é falso se ambos forem falsos)

| P | Q | P OU Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **V** |
| F | V | **V** |
| F | F | **F** |

### **3. "Se eu acordar cedo, então conseguirei pegar o ônibus."**

- **Proposições:**
- P: Eu acordar cedo.
- Q: Conseguirei pegar o ônibus.
- **Representação Lógica:** P → Q
- **Tabela-Verdade:** (A condicional só é falsa no caso "V vai a F")

| P | Q | P →  Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **F** |
| F | V | **V** |
| F | F | **V** |

### **4. "Se eu estudar muito, então passarei na prova e ganharei um presente."**

**Atenção:** Esta expressão possui **3 proposições**, gerando uma tabela de 2^3 = 8 linhas.

- **Proposições:**
- P: Eu estudar muito.
- Q: Passarei na prova.
- R: Ganharei um presente.
- **Representação Lógica:** P → (Q ^ R)
- **Tabela-Verdade:**

| P | Q | R | Q ^ R | P → (Q ^ R) |
| --- | --- | --- | --- | --- |
| V | V | V | V | **V** |
| V | V | F | F | **F** |
| V | F | V | F | **F** |
| V | F | F | F | **F** |
| F | V | V | V | **V** |
| F | V | F | F | **V** |
| F | F | V | F | **V** |
| F | F | F | F | **V** |

### **5. "Eu vou jogar videogame ou vou estudar lógica de programação."**

- **Proposições:**
- P: Eu vou jogar videogame.
- Q: Vou estudar lógica de programação.
- **Representação Lógica:** P OU Q
- **Tabela-Verdade:**

| P | Q | P OU Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **V** |
| F | V | **V** |
| F | F | **F** |

### **6. "Eu comi pizza e tomei refrigerante."**

- **Proposições:**
- P: Eu comi pizza.
- Q: Tomei refrigerante.
- **Representação Lógica:** P ^ Q
- **Tabela-Verdade:**

| P | Q | P ^ Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **F** |
| F | V | **F** |
| F | F | **F** |

### **7. "Se eu tiver dinheiro, então viajarei nas férias."**

- **Proposições:**
- P: Eu tiver dinheiro.
- Q: Viajarei nas férias.
- **Representação Lógica:** P → Q
- **Tabela-Verdade:**

| P | Q | P → Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **F** |
| F | V | **V** |
| F | F | **V** |

### **8. "Eu lerei um livro se e somente se terminar meu trabalho."**

- **Proposições:**
- P: Eu lerei um livro.
- Q: Terminar meu trabalho.
- **Representação Lógica:** P ↔ Q
- **Tabela-Verdade:** (O bicondicional é verdadeiro quando os dois lados são iguais)

| P | Q | P ↔ Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **F** |
| F | V | **F** |
| F | F | **V** |

### **9. "Se estiver sol, então irei à praia ou ao parque."**

**Atenção:** Também possui **3 proposições** (8 linhas).

- **Proposições:**
- P: Estiver sol.
- Q: Irei à praia.
- R: Irei ao parque.
- **Representação Lógica:** P → (Q OU R)
- **Tabela-Verdade:**

| P | Q | R | Q OU R | P → (Q OU R) |
| --- | --- | --- | --- | --- |
| V | V | V | V | **V** |
| V | V | F | V | **V** |
| V | F | V | V | **V** |
| V | F | F | F | **F** |
| F | V | V | V | **V** |
| F | V | F | V | **V** |
| F | F | V | V | **V** |
| F | F | F | F | **V** |

### **10. "Eu farei um bolo se e somente se comprar os ingredientes."**

- **Proposições:**
- P: Eu farei um bolo.
- Q: Comprar os ingredientes.
- **Representação Lógica:** P ↔ Q
- **Tabela-Verdade:**

| P | Q | P ↔ Q |
| --- | --- | --- |
| V | V | **V** |
| V | F | **F** |
| F | V | **F** |
| F | F | **V** |
