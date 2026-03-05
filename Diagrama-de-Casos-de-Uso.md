
# Casos de Uso – Sistema de Cinema

---

## 1. Consultar Filmes em Cartaz

**Ator:** Cliente

### Fluxo Principal

1. O cliente acessa o sistema.
2. O sistema exibe a lista de filmes em cartaz.
3. O cliente visualiza informações como horário, sala e descrição.

### Fluxos Alternativos

* **1A – Nenhum filme disponível:**
  O sistema informa que não há filmes em cartaz.

---

## 2. Comprar Ingresso

**Ator:** Cliente

### Fluxo Principal

1. O cliente seleciona um filme.
2. O cliente escolhe a sessão desejada.
3. O cliente seleciona o assento.
4. O sistema solicita o pagamento.
5. O cliente realiza o pagamento.
6. O sistema confirma o pagamento.
7. O sistema emite o ingresso.

### Fluxos Alternativos

* **2A – Pagamento recusado:**
  O sistema informa falha no pagamento e permite nova tentativa.

* **2B – Assento indisponível:**
  O sistema informa que o assento já foi reservado e solicita nova escolha.

* **2C – Meia-entrada:**
  O cliente opta por meia-entrada e o sistema executa o caso “Validar Direito à Meia-Entrada”.

---

## 3. Reservar Assento

**Ator:** Cliente

### Fluxo Principal

1. O cliente acessa a sessão desejada.
2. O sistema exibe o mapa de assentos.
3. O cliente seleciona um assento disponível.
4. O sistema registra a reserva temporária.

### Fluxos Alternativos

* **3A – Assento já reservado:**
  O sistema impede a seleção e solicita outro assento.

---

## 4. Comprar Meia-Entrada

**Ator:** Cliente

### Fluxo Principal

1. O cliente seleciona a opção meia-entrada.
2. O sistema solicita comprovação.
3. O sistema valida o direito ao benefício.
4. O sistema aplica o desconto na compra.

### Fluxos Alternativos

* **4A – Documento inválido:**
  O sistema nega o desconto e oferece compra como inteira.

---

## 5. Reservar Assento Antecipadamente

**Ator:** Cliente Fidelidade

### Fluxo Principal

1. O cliente fidelidade acessa o sistema.
2. O sistema identifica seu status especial.
3. O cliente escolhe uma sessão futura.
4. O sistema permite reserva antecipada do assento.

### Fluxos Alternativos

* **5A – Cliente não é fidelidade:**
  O sistema bloqueia o benefício.

---

## 6. Emitir Ingresso Gratuito (Aniversário)

**Ator:** Cliente Fidelidade

### Fluxo Principal

1. O cliente acessa sua conta.
2. O sistema verifica se está no mês de aniversário.
3. O sistema libera a opção de ingresso gratuito.
4. O cliente seleciona sessão.
5. O sistema emite o ingresso gratuito.

### Fluxos Alternativos

* **6A – Fora do mês de aniversário:**
  O sistema informa que o benefício não está disponível.

---

## 7. Gerenciar Filmes

**Ator:** Administrador

### Fluxo Principal

1. O administrador acessa o painel administrativo.
2. Seleciona a opção “Gerenciar Filmes”.
3. O sistema permite cadastrar, editar ou remover filmes.
4. O sistema salva as alterações.

### Fluxos Alternativos

* **7A – Dados inválidos:**
  O sistema solicita correção antes de salvar.

---

## 8. Gerenciar Salas

**Ator:** Administrador

### Fluxo Principal

1. O administrador acessa o painel.
2. Seleciona “Gerenciar Salas”.
3. Cadastra ou edita informações da sala.
4. O sistema salva as alterações.

---

## 9. Gerenciar Sessões

**Ator:** Administrador

### Fluxo Principal

1. O administrador seleciona um filme.
2. Define sala e horário.
3. O sistema cria a sessão.
4. O sistema disponibiliza a sessão para venda.

---

## 10. Gerar Relatórios

**Ator:** Administrador

### Fluxo Principal

1. O administrador acessa a área de relatórios.
2. Seleciona o período desejado.
3. O sistema gera relatório de vendas e ocupação.
4. O sistema exibe ou exporta o relatório.

---

## 11. Enviar Relatórios à ANCINE

**Ator:** Administrador

### Fluxo Principal

1. O administrador gera o relatório.
2. Seleciona a opção de envio.
3. O sistema transmite os dados à ANCINE.
4. O sistema confirma o envio.

### Fluxos Alternativos

* **11A – Falha no envio:**
  O sistema informa erro e permite nova tentativa.

---

## 12. Consultar Lista Oficial de Filmes da ANCINE

**Ator:** Administrador

### Fluxo Principal

1. O administrador acessa a opção de consulta.
2. O sistema conecta à base da ANCINE.
3. O sistema exibe a lista oficial de filmes.

### Fluxos Alternativos

* **12A – Falha na conexão:**
  O sistema informa indisponibilidade do serviço.


## Diagrama Casos de Uso
![ProjetoCinema](https://github.com/user-attachments/assets/4ac8e473-4fae-4684-967b-61251a120617)

