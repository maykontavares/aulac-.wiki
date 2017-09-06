#include <stdio.h> /// carregando a biblioteca Standard Input Output /// diretiva de compilação 
#include <conio.h> ///  diretiva para compilar c on imput output para usar o comando getchar 
#include <stdlib.h> /// diretiva de compilação standrd library para usar o comando system 
//using namespace std;

class conta {
private: /// Declarando os atribudos privados...
	float saldo;
public: /// Declarando os metodos publicos ...
	int  impriMenu();
	void inicializar();
	void consultarSaldo();
	void depositarValor (float quanto);
	void sacarValor (float quanto);		
}; 

/// float saldo; //declarando a variavel "saldo" do tipo real na memoria do computador 

void conta::inicializar(){
	saldo = 0;
}

int conta::impriMenu(){
	system ("cls");
	printf(" \n\n Bem vindo ao programa e ele esta top");
	printf(" \n ");
	printf(" \n 1 - Consultar Saldo ");
	printf(" \n 2 - Depositar ");
	printf(" \n 3 - Sacar ");
	printf(" \n 4 - Sair");
	printf(" \n ");
	printf(" \n Informe a sua opcao:");
	int resposta;
	scanf ("%i" ,&resposta);
	return(resposta);
}

void conta::consultarSaldo () {
	printf("\n O saldo em conta corrente -> %2.2f", saldo );
}

void conta::depositarValor(float quanto) { // função depositar (o que esta entre parentese e uma assinatura da função) 
	if (quanto <= 0) {
		printf(" \n Atencao!!! Coloca dinheiro nessa bagaça ai !!!" );
	}
	else {
	saldo = saldo + quanto;
	printf (" \n Deposito realizado com sucesso!!!");
	}
}
	
void conta::sacarValor (float quanto ) {
	if ((quanto <= saldo) & (quanto >0 )){
		saldo = saldo - quanto;
		printf(" \n Saque realizado com sucesso...");
	}
	else {
		printf ("\n Saldo insuficiente na conta?! ");
	}
}

int main () {  /// metodo principal do programa. retorna inteiro 
	int opcao;
	float valor;
	/// Estamos instacianado um objeto chamado minhaConta
	conta minhaConta; 
	minhaConta.inicializar() ;
	do {
		opcao = minhaConta.impriMenu();
		
		if (opcao == 1) {
		minhaConta.consultarSaldo();
		}
	else if (opcao == 2) {
		printf(" \n Informe o valor a depositar: ");
		scanf ("%f" ,&valor);
		minhaConta.depositarValor(valor) ;
		minhaConta.saldo = 10;
		}
	
	else if (opcao == 3) {
		printf (" \n fala o valor abestado: ");
		scanf("%f" ,&valor);
		minhaConta.sacarValor(valor);
	}
	else{
		printf ("\n\n sai fora do meu banco!!! ");
	}
	getch();
}
	while (opcao < 4);
	
}