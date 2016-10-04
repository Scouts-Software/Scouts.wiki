# Accounts
Es la parte de la página donde se trabaja con todo las cuentas, el único usuario que puede trabajar con esta parte el es Contador.

## Base de Datos:
- AccountStatus:
 - name
 - start
 - close
 - wallet
- Wallet
 - name
 - creation
 - amount
- Transactions
 - name
 - description
 - date
 - amount
 - destination
- Event
name
 - description
 - start
 - close
- Items
 - name
 - description
 - cost
 - presupuesto
 - quantity
- Budget
 - name
 - description
 - event
- Sale
 - name
 - seller
 - event
 - transaction
 - amount
 - quantity
- PersonalAccount
 - name
 - start
 - amount
 - inscription

## Signals

---

- sender : Event
- name : create_account_status_for_event
- does : Crea un AccountStatus cuando se crea un nuevo evento

---

- sender : Event
- name : create_budget_for_event
- does : Crea un Budget cuando se crea un nuevo evento

---

- sender : AccountStatus
- name : create_wallet_for_account_status
- does : Crea un Wallet cuando se crea una nueva account status

---

- sender : Sale
- name : create_transactions_for_sale
- does : Crea una Transaction cuando se crea una nueva sale

---

- sender : Transactions
- name : apply_transactions_amount_for_wallet
- does : Aplica el monto de la transaction en la wallet especificada

---
