# Data Preparation - Guia Completo

## Introdução
A preparação de dados é fundamental para o sucesso de modelos de machine learning. Vamos explorar cada etapa do processo.

## Tratamento de Duplicatas

### Código
```python
# Verificar duplicatas
duplicatas = df.duplicated().sum()

# Remover duplicatas
df = df.drop_duplicates()
```

## Tratamento de Dados Faltantes

### Identificação
```python
# Verificar valores faltantes
missing_values = df.isnull().sum()
missing_percentage = (missing_values / len(df)) * 100
```

### Estratégias de Tratamento
```python
# Método 1: Imputação com SimpleImputer
from sklearn.impute import SimpleImputer
imputer = SimpleImputer(strategy='median')
df['coluna'] = imputer.fit_transform(df[['coluna']])

# Método 2: Preenchimento com valor específico
df['coluna'].fillna('NoValue', inplace=True)

# Método 3: Remoção de colunas
df = df.drop(columns=['coluna_problematica'])
```

## Scaling (Escalonamento)

### StandardScaler
```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
df['coluna'] = scaler.fit_transform(df[['coluna']])
```

**Quando usar:**
- Dados com distribuição normal
- Sem outliers significativos

### RobustScaler
```python
from sklearn.preprocessing import RobustScaler
scaler = RobustScaler()
df['coluna'] = scaler.fit_transform(df[['coluna']])
```

**Quando usar:**
- Dados com outliers
- Distribuição não normal

### MinMaxScaler
```python
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler()
df['coluna'] = scaler.fit_transform(df[['coluna']])
```

**Quando usar:**
- Features com valores positivos
- Dados sem outliers significativos

## Encoding de Variáveis Categóricas

### One-Hot Encoding
```python
# Para variáveis categóricas múltiplas
df_encoded = pd.get_dummies(df, columns=['categoria'])
```

### Label Encoding
```python
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
df['categoria'] = le.fit_transform(df['categoria'])
```

### Binary Encoding
```python
# Para variáveis binárias
df['binary_feature'] = df['binary_feature'].map({'Yes': 1, 'No': 0})
```

## Verificação Final
```python
# Verificar tipos de dados
print(df.dtypes)

# Verificar valores faltantes
print(df.isnull().sum())

# Verificar dimensões do dataset
print(df.shape)
```

**Lembre-se:**
- Sempre documente suas transformações
- Mantenha consistência nas transformações
- Aplique as mesmas transformações em dados de teste
- Evite data leakage

Citations:
[1] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/18183427/ee62a619-0065-44e9-87ca-4b0776f7771c/Data-preparation.pdf
[2] https://pplx-res.cloudinary.com/image/upload/v1734403056/user_uploads/tyjiNkSXnZKJpAZ/image.jpg
[3] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/18183427/e2595af4-7257-4e91-ba4d-7b4119fb2df1/richtext_converted_to_markdown-2.md