# ⚙️ Scripts Linux para Processamento de Logs e Automação

Este repositório contém os scripts e exemplos desenvolvidos durante o curso **"Linux: criando script para processamento de arquivos de logs" da Alura**. O projeto foca em utilizar o Shell Script (Bash) e comandos nativos do Linux para automatizar tarefas de rotina, especialmente a manipulação e análise de logs.

## 🚀 O que foi aprendido e praticado

Durante o curso, as seguintes habilidades e conceitos foram abordados e aplicados nos scripts:

| Conceito | Comandos e Habilidades |
| :--- | :--- |
| **Scripts Bash** | Criação e execução de scripts (`.sh`), variáveis e estruturas condicionais. |
| **Permissões e Grupos** | Gerenciamento de permissões (`chmod`), usuários e grupos (`chown`, `usermod`, `groupadd`). |
| **Busca e Filtros** | Utilização de comandos para realizar buscas (`find`), criar filtros (`grep`, `awk`, `sed`) e modificar conteúdo. |
| **Manipulação de Arquivos**| Ordenação de informações (`sort`), remoção de duplicatas (`uniq`) e comparação de arquivos (`diff`). |
| **Análise de Dados** | Extração de valores numéricos de arquivos para análise e contagem de linhas/palavras (`wc`). |
| **Compressão e Backup** | Compactação e descompactação de arquivos (`tar`, `zip`, `gzip`). |
| **Agendamento de Tarefas**| Automatização da execução de scripts e comandos utilizando o agendador de tarefas (`cron` e `crontab`). |

## 🛠️ Como Executar os Scripts

Para testar e executar os scripts, siga os passos abaixo:

1.  **Clone o repositório:**
    ```bash
    git clone [link suspeito removido]
    cd linux-scripts-processamento-logs
    ```
2.  **Dê permissão de execução:**
    ```bash
    chmod +x scripts/*.sh
    ```
3.  **Execute um script (exemplo):**
    ```bash
    ./scripts/monitoramento_logs.sh
    ```
    *Obs: Certifique-se de que o ambiente Linux (como WSL, máquina virtual ou ambiente nativo) e os arquivos de log de exemplo estejam configurados corretamente.*

---
