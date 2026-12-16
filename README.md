# Ransomware Simulado em Python 🔐

> **Aviso:** este projeto é um exercício educacional, executado em um ambiente controlado, com arquivos de teste fictícios. Não deve ser usado contra sistemas, dados ou pessoas que não sejam do próprio autor.

## 📌 Sobre o projeto

Este repositório documenta a implementação de um **ransomware simulado** em Python, desenvolvido como parte do desafio prático do curso. O objetivo é entender, na prática, como um ransomware sequestra arquivos, como a criptografia é aplicada e como a vítima poderia recuperar os dados, além de refletir sobre medidas de defesa.

### Objetivos de aprendizagem

- Compreender o funcionamento prático de um ransomware.
- Criar arquivos de teste e um script que criptografa e descriptografa esses arquivos.
- Documentar as falhas do modelo e as formas de prevenção e defesa.
- Organizar o experimento em um repositório público como portfólio técnico.

## 🗂️ Estrutura do projeto

```
virus/
├── ransoware.py          # Gera a chave, criptografa os arquivos e exibe a mensagem de resgate
├── descriptografar.py    # Carrega a chave e restaura os arquivos originais
├── chave.key             # Chave de criptografia gerada pelo script (Fernet)
├── LEIA ISSO.txt         # Mensagem de "resgate" deixada na pasta
└── teste_files/          # Pasta com os arquivos de teste
    ├── dados_confidenciais
    └── senhas.txt
```

## 🧪 Ambiente e tecnologias

- **Linguagem:** Python 3.15 (pythoncore)
- **Biblioteca:** `cryptography` (módulo `Fernet`)
- **Bibliotecas padrão:** `os`
- **Editor:** VS Code, com terminal integrado no Windows

Instalação da dependência:

```bash
pip install cryptography
```

## 📄 Arquivos de teste

Antes da execução, foram criados arquivos fictícios dentro de `teste_files/`:

| Arquivo | Conteúdo | Finalidade |
|---|---|---|
| `dados_confidenciais` | Nomes fictícios | Simular um arquivo com informações pessoais |
| `senhas.txt` | Sequências numéricas (`123`, `456`, `789`) | Simular um arquivo sensível |

![Arquivo dados_confidenciais antes da criptografia](images/1.png)

![Arquivo senhas.txt antes da criptografia](images/2.png)

## ⚙️ Como o ransomware funciona

O script `ransoware.py` é dividido em quatro etapas principais:

1. **Gerar e salvar a chave:** a função `gerar_chave()` cria uma chave com `Fernet.generate_key()` e a grava em `chave.key`.
2. **Carregar a chave:** a função `carregar_chave()` lê o arquivo `chave.key` para ser usada na criptografia.
3. **Criptografar um arquivo:** a função `criptografar_arquivo()` lê o conteúdo do arquivo, aplica `f.encrypt()` e sobrescreve o arquivo original com os dados criptografados.
4. **Encontrar os arquivos alvo:** a função `encontrar_arquivos()` percorre a pasta com `os.walk()` e monta a lista de arquivos a serem criptografados, ignorando o próprio script e os arquivos `.key`.

![Código do ransomware.py](images/3.png)

Ao executar o script, o terminal exibe a mensagem **"Ransomware executado! Arquivos criptografados!"**, e a pasta passa a conter o arquivo `LEIA ISSO.txt` como mensagem de resgate.

![Execução do ransomware no terminal](images/3.png)

### Chave de criptografia

O arquivo `chave.key` contém a chave Fernet em formato Base64. Por questões de segurança, o conteúdo da chave não é reproduzido neste repositório.

![Arquivo chave.key gerado](images/4.png)

## 🔓 Como a descriptografia funciona

O script `descriptografar.py` faz o caminho inverso:

1. Carrega a chave salva em `chave.key`.
2. Percorre a pasta `teste_files/` e localiza os arquivos.
3. Para cada arquivo, usa `f.decrypt()` para recuperar o conteúdo original e o regrava no disco.

Ao final, o terminal exibe **"Arquivos restaurados com sucesso"**.

![Execução do descriptografar.py no terminal](images/5.png)

Após a restauração, o conteúdo de `senhas.txt` volta a ficar legível:

![senhas.txt restaurado](images/6.png)

## ▶️ Passo a passo para reproduzir

1. Crie a pasta `teste_files/` e adicione os arquivos de teste.
2. Execute o ransomware:
   ```bash
   python ransoware.py
   ```
3. Verifique que os arquivos de `teste_files/` estão criptografados e que `chave.key` foi criado.
4. Execute o descriptografador:
   ```bash
   python descriptografar.py
   ```
5. Confirme que os arquivos voltaram ao conteúdo original.

## 🧠 Análise e observações

- **A chave ficou na mesma pasta dos arquivos.** Em um ataque real, isso permitiria a recuperação sem pagamento. Um ransomware real guardaria a chave em um servidor remoto, o que torna a recuperação dependente do atacante.
- **Os arquivos são sobrescritos.** O script lê e regrava o arquivo original, sem manter uma cópia. Isso mostra por que backups offline são fundamentais.
- **A busca de arquivos é simples.** A função de busca percorre tudo o que estiver na pasta, sem filtros de extensão ou de diretórios protegidos.
- **Não há camadas de proteção.** Nenhuma verificação de permissão, de integridade ou de origem é feita antes de criptografar.

## ⌨️ Keylogger Simulado

Além do ransomware, este projeto inclui um **keylogger simulado**, script que registra as teclas pressionadas em um arquivo de texto. O objetivo é entender como esse tipo de malware captura informações digitadas pela vítima e quais sinais podem indicar sua presença.

### Como o keylogger funciona

O script `keylogger.py` utiliza a biblioteca `pynput` para escutar o teclado e chama a função `on_press()` a cada tecla pressionada:

- **Teclas normais** (letras, números e símbolos) têm o caractere gravado diretamente em `log.txt`, através de `key.char`.
- **Teclas especiais** (espaço, enter, tab, backspace, entre outras) não possuem o atributo `char`, então geram um `AttributeError`. O código trata essa exceção e grava um equivalente para cada tecla (espaço, quebra de linha, tabulação etc.).
- **Teclas modificadoras** (shift, ctrl, alt, caps lock e cmd) são listadas no conjunto `IGNORAR` para não poluir o registro.

![Código do keylogger.py e erro durante a execução](images/7.png)

### Resultado da captura

O arquivo `log.txt` armazena o texto digitado durante os testes. As repetições de trechos se devem às execuções sucessivas do experimento. Teclas não mapeadas aparecem como marcadores, como `[ESC]`, ou como caracteres de controle, como `SOH` e `SYN`.

![Conteúdo do arquivo log.txt capturado](images/8.png)

### Erro encontrado durante os testes

Em uma das execuções, o programa encerrou com o erro `LookupError: unknown encoding: utf-9`. A causa foi um erro de digitação na linha 21, onde o código usava `encoding="utf-9"` em vez de `encoding="utf-8"`. Corrigido o nome da codificação, a gravação do log passou a funcionar normalmente.

> **Aprendizado:** erros de sintaxe em nomes de parâmetros, como o encoding, só aparecem em tempo de execução. Revisar o código e ler com atenção o traceback no terminal ajuda a localizar o problema rapidamente.

### Observações sobre o keylogger

- **O log é texto puro, sem criptografia.** Qualquer pessoa com acesso ao arquivo consegue lê-lo, o que mostra o risco de dados sensíveis, como senhas, serem expostos.
- **O mapeamento de teclas é incompleto.** Algumas teclas especiais ainda aparecem como marcadores ou caracteres de controle, o que mostra a dificuldade de traduzir todas as entradas do teclado.
- **Não há ocultação.** O script roda em uma janela visível e não tenta se esconder do usuário. Um malware real usaria técnicas de furtividade, justamente o que torna sua detecção difícil.
- **Uso ético:** keyloggers só devem ser executados na própria máquina, em testes controlados, e nunca para monitorar outras pessoas sem consentimento.

### Como detectar e se proteger de keyloggers

| Medida | Como ajuda |
|---|---|
| **Antivírus / EDR** | Detectam processos que acessam o teclado globalmente. |
| **Verificação de processos** | Permite identificar scripts ou programas desconhecidos em execução. |
| **Gerenciadores de senha** | Reduzem a digitação manual de credenciais. |
| **Autenticação em dois fatores** | Impede o uso de uma senha capturada isoladamente. |
| **Teclado virtual** | Evita a captura de teclas em sistemas comprometidos, em situações específicas. |
| **Atualizações do sistema** | Reduzem as brechas que permitem a instalação de malwares. |

## 🛡️ Reflexão sobre defesa e prevenção

| Medida | Como ajuda |
|---|---|
| **Backups regulares e offline** | Permitem restaurar os dados sem pagar o resgate. |
| **Antivírus / EDR** | Detectam comportamentos suspeitos, como muitas alterações de arquivos em pouco tempo. |
| **Firewall** | Dificulta a comunicação com servidores de comando e controle e a propagação na rede. |
| **Sandboxing** | Permite executar arquivos suspeitos isolados do sistema principal. |
| **Princípio do menor privilégio** | Limita quais pastas e arquivos um programa consegue alterar. |
| **Atualizações e controle de acesso** | Reduzem as brechas exploradas por malwares. |
| **Conscientização do usuário** | Ajuda a identificar anexos e links maliciosos, a principal porta de entrada de ransomwares. |

## 🚧 Limitações do simulador

- Não há propagação pela rede.
- A mensagem de resgate é apenas um arquivo de texto local.
- A chave é armazenada sem proteção.
- Não há mecanismos de evasão de antivírus, o que é intencional para fins educacionais.

## ✅ Conclusão

A simulação mostrou, de forma prática, como a criptografia simétrica pode ser usada para tornar arquivos inacessíveis e como a recuperação depende totalmente da chave. Mais importante do que o código em si, o projeto reforça que **backups, detecção comportamental e conscientização** são as principais defesas contra ransomwares no mundo real.

---

📁 **Dica para o GitHub:** crie uma pasta `images/` na raiz do repositório e renomeie as capturas para `1.png` a `6.png`, para que as imagens apareçam corretamente no README.
