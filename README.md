# 📦 Sistema de Gestão de Stock de Materiais Escolares

## 📚 Descrição do Exercício

Este projeto foi desenvolvido em Python com o objetivo de criar um sistema simples para **gestão de stock de materiais escolares**.

O programa permite:

- 📥 Registar novos materiais
- 🔍 Consultar o stock existente
- 🔄 Atualizar quantidades (adicionar/remover)
- 📊 Visualizar todo o stock
- 💾 Exportar os dados para um ficheiro

---

## 🧠 Funcionamento do Programa

O sistema utiliza um **dicionário (`stock`)** para armazenar os materiais e respetivas quantidades:

```python
stock = {
    "canetas": 100,
    "cadernos": 50
}
