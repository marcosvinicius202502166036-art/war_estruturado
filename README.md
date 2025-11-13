# war_estruturado
Projeto em C para o desafio War Estruturado – Estruturas de dados, ponteiros e alocação dinâmica
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char nome[30];
    char cor[20];
    int tropas;
} Territorio;

// Vetor de territórios
Territorio territorios[100];
int qtdTerritorios = 0;

// Função para adicionar território
void adicionarTerritorio(char nome[], char cor[], int tropas) {
    strcpy(territorios[qtdTerritorios].nome, nome);
    strcpy(territorios[qtdTerritorios].cor, cor);
    territorios[qtdTerritorios].tropas = tropas;
    qtdTerritorios++;
}

// Mostrar territórios
void mostrarTerritorios() {
    printf("Territórios cadastrados:\n");
    for(int i = 0; i < qtdTerritorios; i++) {
        printf("%d. %s | Cor: %s | Tropas: %d\n", i+1, territorios[i].nome, territorios[i].cor, territorios[i].tropas);
    }
}

int main() {
    int opcao;
    char nome[30], cor[20];
    int tropas;

    do {
        printf("\n1. Adicionar território\n2. Mostrar territórios\n0. Sair\nEscolha: ");
        scanf("%d", &opcao);

        switch(opcao) {
            case 1:
                printf("Nome do território: ");
                scanf("%s", nome);
                printf("Cor do território: ");
                scanf("%s", cor);
                printf("Número de tropas: ");
                scanf("%d", &tropas);
                adicionarTerritorio(nome, cor, tropas);
                break;
            case 2:
                mostrarTerritorios();
                break;
            case 0:
                printf("Saindo...\n");
                break;
            default:
                printf("Opção inválida!\n");
        }
    } while(opcao != 0);

    return 0;
}
