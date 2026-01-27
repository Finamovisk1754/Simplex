# 📘 Simplex com Análise de Sensibilidade – Streamlit App

Este projeto implementa o **Método Simplex para Programação Linear**, incluindo **Análise de Sensibilidade completa**, tudo em uma **interface web interativa desenvolvida com Streamlit**.

## 🚀 Funcionalidades

### ✅ 1. Resolução de Programação Linear
- Maximização da função objetivo
- Restrições do tipo `≤` ou `≥`
- Conversão automática para forma padrão

### ✅ 2. Método Simplex Completo
- Tableau do Simplex montado automaticamente
- Pivotamento linha a linha
- Verificação de limites, soluções ótimas e inviabilidade

### ✅ 3. Análise de Sensibilidade
- Cálculo de preços-sombra (duais)
- Intervalos de variação dos recursos

### ✅ 4. Variação Simultânea
- Verifica alteração na base com Δ simultâneo

### ✅ 5. Interface Gráfica via Streamlit
- Dinâmico para número de variáveis
- Tabelas com pandas

## 📦 Tecnologias Utilizadas
| Tecnologia | Uso |
|------------|-----|
| Python     | Lógica matemática e processamento |
| NumPy      | Manipulação de matrizes |
| Pandas     | Tabelas e análises de sensibilidade |
| Streamlit  | Interface web interativa |

## ▶️ Como executar
```bash
pip install -r requirements.txt
streamlit run proj.py

