Aula: Data Preparation (Preparação de Dados)
--------------------------------------------

1\. Introdução
--------------

A preparação de dados é fundamental para o sucesso de modelos de machine learning. Vamos explorar cada etapa do processo.

2\. Tratamento de Duplicatas
----------------------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Verificar duplicatas  duplicatas = df.duplicated().sum()  # Remover duplicatas  df = df.drop_duplicates()   `

**Por que remover duplicatas?**

*   Evita data leakage
    
*   Previne viés no modelo
    
*   Mantém a integridade dos dados
    

3\. Tratamento de Dados Faltantes
---------------------------------

Identificação
-------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Verificar valores faltantes  missing_values = df.isnull().sum()  missing_percentage = (missing_values / len(df)) * 100   `

Estratégias de Tratamento
-------------------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Método 1: Imputação com SimpleImputer  from sklearn.impute import SimpleImputer  imputer = SimpleImputer(strategy='median')  df['coluna'] = imputer.fit_transform(df[['coluna']])  # Método 2: Preenchimento com valor específico  df['coluna'].fillna('NoValue', inplace=True)  # Método 3: Remoção de colunas  df = df.drop(columns=['coluna_problematica'])   `

4\. Scaling (Escalonamento)
---------------------------

StandardScaler
--------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pythonfrom sklearn.preprocessing import StandardScaler  scaler = StandardScaler()  df['coluna'] = scaler.fit_transform(df[['coluna']])   `

**Quando usar:**

*   Dados com distribuição normal
    
*   Sem outliers significativos
    

RobustScaler
------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pythonfrom sklearn.preprocessing import RobustScaler  scaler = RobustScaler()  df['coluna'] = scaler.fit_transform(df[['coluna']])   `

**Quando usar:**

*   Dados com outliers
    
*   Distribuição não normal
    

MinMaxScaler
------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pythonfrom sklearn.preprocessing import MinMaxScaler  scaler = MinMaxScaler()  df['coluna'] = scaler.fit_transform(df[['coluna']])   `

**Quando usar:**

*   Features com valores positivos
    
*   Dados sem outliers significativos
    

5\. Encoding de Variáveis Categóricas
-------------------------------------

One-Hot Encoding
----------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Para variáveis categóricas múltiplas  df_encoded = pd.get_dummies(df, columns=['categoria'])   `

Label Encoding
--------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pythonfrom sklearn.preprocessing import LabelEncoder  le = LabelEncoder()  df['categoria'] = le.fit_transform(df['categoria'])   `

Binary Encoding
---------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Para variáveis binárias  df['binary_feature'] = df['binary_feature'].map({'Yes': 1, 'No': 0})   `

6\. Feature Engineering
-----------------------

Transformações Cíclicas
-----------------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Para dados temporais cíclicos (ex: meses, horas)  df['sin_mes'] = np.sin(2 * np.pi * df['mes'] / 12)  df['cos_mes'] = np.cos(2 * np.pi * df['mes'] / 12)   `

7\. Verificação Final
---------------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python# Verificar tipos de dados  print(df.dtypes)  # Verificar valores faltantes  print(df.isnull().sum())  # Verificar dimensões do dataset  print(df.shape)   `

**Lembre-se:**

*   Sempre documente suas transformações
    
*   Mantenha consistência nas transformações
    
*   Aplique as mesmas transformações em dados de teste
    
*   Evite data leakage