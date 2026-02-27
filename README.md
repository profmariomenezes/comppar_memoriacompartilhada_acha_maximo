# Diretrizes para o Relatório (Evidências)

O relatório não deve ser apenas um "copia e cola" de código. Ele deve ser um documento analítico (em PDF) contendo:

1. Especificações do Ambiente: Descreva a máquina onde os testes foram executados (Processador, quantidade de núcleos físicos e lógicos, Sistema Operacional, quantidade de RAM).

2. Prints de Execução: Capturas de tela do terminal mostrando a compilação e execução dos códigos.

3. Análise de Desempenho: Sempre que aplicável, compare o tempo de execução da versão Sequencial (Baseline) com a versão Paralela. Calcule o Speedup ($S=T_{sequencial}/T_{paralelo}$).

4. Trechos de Código Relevantes: Não cole o código inteiro no PDF. Destaque apenas as partes relevantes que queira destacar. Lembre-se de submeter os arquivos .c completos no GitHub.

5. Atenção à Compilação em C: `gcc meu_programa.c -o meu_programa -Wall`
