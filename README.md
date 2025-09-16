# Recursividade_simples_java
Calcula o fatorial de um número por meio de recursividade


class Fatorial{
    int factR(int n){        //método que irá calcular o fatorial
        int result;
        
        if(n==1){
            return 1;
        }else{
            result=factR(n-1)*n;      //utizada de recursividade
            return result;
        }
    }
}

//classe principal
class Main{
    public static void main(String[]args){
        Fatorial f=new Fatorial();               //cria um objeto
        
        System.out.println("Fatorial de 5 é: "+f.factR(5));       //chama o método passando um parâmetro
    }
}
