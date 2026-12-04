[README.md](https://github.com/user-attachments/files/35842206/README.md)
# App-Previsao-Preco-Carro-Usado# 🚗 Previsor de Preço de Carro Usado

Aplicativo web simples que usa **regressão linear com TensorFlow** para estimar o preço de um carro usado a partir da sua **quilometragem** (em milhas). A interface é feita com **Streamlit**: você move um *slider* e o preço estimado aparece na hora.

Projeto pensado para estudo: o código é comentado como um tutorial e usa dados sintéticos, então roda sem precisar de nenhum arquivo externo.

## ✨ O que o projeto faz

- Gera 200 carros usados fictícios (quilometragem × preço) com ruído realista.
- Treina um modelo de **um único neurônio** (`Dense(1)`), que aprende a equação `preço = w × milhas + b`.
- Permite escolher a quilometragem com `st.slider` e mostra o **preço estimado**.
- Exibe gráficos: dados reais, reta aprendida pelo modelo e curva de erro do treino.
- Mostra os valores aprendidos de `w` (peso) e `b` (viés).

## 🧰 Tecnologias

| Ferramenta | Para que serve |
|---|---|
| Python 3.13 | Linguagem do projeto |
| TensorFlow / Keras (≥ 2.21) | Criar e treinar o modelo |
| Streamlit | Interface web com o slider |
| NumPy e pandas | Dados e tabelas |

## 📁 Estrutura do projeto

```
car-price-app/
├── app.py              # Aplicativo completo (dados, modelo e interface)
├── requirements.txt    # Bibliotecas necessárias
├── README.md           # Este arquivo
└── .vscode/
    └── launch.json     # Atalho do F5 para rodar o Streamlit no VS Code
```

## ✅ Pré-requisitos

- **Python 3.13** (o TensorFlow 2.21 tem instaladores para ele no Windows, Linux e macOS com chip Apple).
- Mac com chip Intel: use o **Python 3.12**.
- Visual Studio Code (opcional, mas recomendado) com a extensão **Python**.

Para conferir sua versão:

```bash
python --version
```

## 🚀 Instalação

### 1. Entre na pasta do projeto

```bash
cd car-price-app
```

### 2. Crie o ambiente virtual com o Python 3.13

O ambiente virtual (`.venv`) é uma pasta isolada de bibliotecas, só para este projeto.

**Windows (PowerShell):**
```powershell
py -3.13 -m venv .venv
```

**macOS / Linux:**
```bash
python3.13 -m venv .venv
```

### 3. Ative o ambiente

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

Se der certo, aparece `(.venv)` no início da linha do terminal.

> **Windows: erro "a execução de scripts foi desabilitada"?**
> Rode `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (e responda `S`) e tente ativar de novo.
> Se preferir não alterar nada, use só nesta janela: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

### 4. Instale as bibliotecas

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

O TensorFlow é grande (centenas de MB), então a instalação pode demorar alguns minutos.

### 5. (Opcional) Teste o TensorFlow

```bash
python -c "import tensorflow as tf; print(tf.__version__)"
```

## ▶️ Como executar

Com o ambiente ativo, na pasta do projeto:

```bash
python -m streamlit run app.py
```

O navegador abre em **http://localhost:8501**. Para parar o app, aperte `Ctrl+C` no terminal.

### Pelo VS Code (tecla F5)

1. Abra a pasta do projeto em **File → Open Folder**.
2. Aperte `Ctrl+Shift+P`, escolha **Python: Select Interpreter** e selecione o que está dentro de `.venv`.
3. Aperte **F5** e escolha **Streamlit: run app.py**.

> ⚠️ **Não use o botão "Run Python File" (▶).** Um app Streamlit precisa ser iniciado pelo comando `streamlit run`. Pelo botão de play, o Python executa o arquivo uma vez e nada aparece no navegador.

## 🧠 Como funciona

O fluxo do `app.py` tem cinco etapas:

1. **Imports**: carrega as bibliotecas (e silencia as mensagens longas do TensorFlow).
2. **`make_data()`**: cria os dados sintéticos com a regra "carro novo vale US$ 30 mil e perde US$ 120 a cada 1.000 milhas", mais ruído aleatório.
3. **`train_model()`**: cria um modelo `Sequential` com uma camada `Dense(1)` e treina por 150 épocas com o otimizador Adam e erro quadrático médio (MSE).
4. **`st.slider`**: você escolhe a quilometragem, de 5.000 a 200.000 milhas.
5. **`model.predict()`**: o modelo calcula o preço e o app mostra o resultado e os gráficos.

### Conceitos importantes

- **Regressão linear:** ajustar uma reta `preço = w × milhas + b` aos dados. `w` é quanto o preço cai a cada milha e `b` é o preço com zero milhas.
- **Unidades:** a quilometragem está em milhares de milhas e o preço em milhares de dólares. Números pequenos deixam o treino mais estável e rápido. O app converte de volta para dólares na tela.
- **Cache (`@st.cache_data` e `@st.cache_resource`):** o Streamlit executa o script inteiro a cada movimento do slider. O cache garante que os dados e o treino aconteçam **uma única vez**.

### Resultado esperado

Com os dados do exemplo, o modelo deve aprender valores próximos a:

| Parâmetro | Valor aproximado | Significado |
|---|---|---|
| `w` | **-0,12** | Perde cerca de US$ 120 a cada 1.000 milhas |
| `b` | **30** | Cerca de US$ 30 mil com zero milhas |

## 🔧 Como personalizar

### Usar dados reais em vez dos sintéticos

Substitua o corpo de `make_data()` por a leitura de um CSV. O DataFrame precisa ter as colunas `miles_k` (milhares de milhas) e `price_k` (milhares de dólares):

```python
@st.cache_data
def make_data() -> pd.DataFrame:
    df = pd.read_csv("carros.csv")           # seu arquivo
    return df[["miles_k", "price_k"]]
```

### Mudar o treino

Em `train_model()`, experimente alterar:

- `epochs=150` para `10`: o modelo aprende pior, e dá para ver na curva de erro.
- `learning_rate=0.1` para `0.001`: o treino fica bem mais lento.

## 🩺 Solução de problemas

| Problema | Causa provável | Solução |
|---|---|---|
| `streamlit não é reconhecido` | Env inativo ou bibliotecas não instaladas | Ative o `.venv` e rode `python -m pip install -r requirements.txt`. Use `python -m streamlit run app.py` |
| `No matching distribution found for tensorflow` | Python do env não é compatível | Confira `python --version`. Use 3.13 (ou 3.12 em Mac Intel) e recrie o env |
| Erro ao importar o TensorFlow no Windows | Falta o Visual C++ | Instale o *Microsoft Visual C++ Redistributable* (x64) mais recente |
| `Port 8501 is already in use` | Porta ocupada | Rode `python -m streamlit run app.py --server.port 8502` |
| `py` não é reconhecido (Windows) | Python sem PATH | Reinstale o Python marcando "Add python.exe to PATH" |

Para recriar o ambiente do zero:

```powershell
deactivate
Remove-Item -Recurse -Force .venv
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## 📚 Próximos passos para estudar

- Adicionar mais variáveis (ano do carro, marca) e criar uma regressão múltipla.
- Separar os dados em treino e teste e calcular métricas como MAE e R².
- Salvar o modelo treinado com `model.save()` e carregá-lo no app em vez de treinar toda vez.
- Publicar o app no Streamlit Community Cloud.

## 📄 Licença

Projeto de estudo, de uso livre. Adapte e compartilhe como quiser.
