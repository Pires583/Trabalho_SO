# Trabalho_SO

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <time.h>
#include <sys/wait.h>

#define PIPE_CARREGAMENTO "pipe_carregamento"
#define PIPE_ALERTAS      "pipe_alertas"

// Potências disponíveis para diferentes modelos de carros elétricos (em kW)
int potencias_disponiveis[] = {11, 22, 50, 100, 150, 300};
int num_potencias = 6;

// Função executada por cada processo filho (cada posto de carregamento)
void executar_posto_carregamento(int id_posto) {
    pid_t meu_pid = getpid();
    printf("[POSTO %d] Início do posto com PID: %d\n", id_posto, meu_pid);

    // Abrir os pipes para escrita
    int fd_carregamento = open(PIPE_CARREGAMENTO, O_WRONLY);
    int fd_alertas = open(PIPE_ALERTAS, O_WRONLY);

    if (fd_carregamento == -1 || fd_alertas == -1) {
        perror("[POSTO] Erro ao abrir os pipes para escrita. O gestor_energia está a correr?");
        exit(EXIT_FAILURE);
    }

    srand(time(NULL) ^ meu_pid); // Semente aleatória única por processo

    // Ciclo de funcionamento do posto
    while (1) {
        // 1. Escolher uma potência aleatória e enviar como inteiro pelo pipe de dados
        int indice_aleatorio = rand() % num_potencias;
        int potencia_enviada = potencias_disponiveis[indice_aleatorio];

        write(fd_carregamento, &potencia_enviada, sizeof(int));
        
        printf("[POSTO PID %d] A fornecer potência: %d kW\n", meu_pid, potencia_enviada);

        // Aguardar 1 segundo real antes do próximo envio
        sleep(1);
    }

    close(fd_carregamento);
    close(fd_alertas);
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Uso correto: %s <numero_de_postos>\n", argv[0]);
        exit(EXIT_FAILURE);
    }

    int n_postos = atoi(argv[1]);
    if (n_postos <= 0) {
        fprintf(stderr, "O número de postos deve ser um inteiro maior que zero.\n");
        exit(EXIT_FAILURE);
    }

    printf("[SIMULADOR] A criar %d postos de carregamento...\n", n_postos);

    // Criar os processos filhos (postos)
    for (int i = 0; i < n_postos; i++) {
        pid_t pid = fork();

        if (pid < 0) {
            perror("Erro no fork()");
            exit(EXIT_FAILURE);
        } else if (pid == 0) {
            // Processo Filho: entra na função do posto e não sai de lá
            executar_posto_carregamento(i + 1);
            exit(EXIT_SUCCESS);
        }
    }

    // Processo Pai: espera por todos os filhos (fica em espera)
    for (int i = 0; i < n_postos; i++) {
        wait(NULL);
    }

    return 0;
}
