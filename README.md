"# 2D_Array.java-RAC" 
import java.util.*;


public class Main{
    public static void main(String args[]) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();


        int matrix[][] = new int[n][m];
        for(int i=0; i<n; i++) {
            for(int j=0; j<m; j++) {
                matrix[i][j] = sc.nextInt();
            }
        }


        System.out.println("The transpose of the matrix is : ");
        //To print transpose
        for(int j=0; j<m ;j++) {
            for(int i=0; i<n; i++) {
                System.out.print(matrix[i][j]+" ");
            }
            System.out.println();
        }
    }
}



//program to add 2*2 matrix
import java.util.Scanner;
public class Main {
    public static void main(String[] args){
        if(args.length<1){
            System.out.println("plz provide value of N for cammond line ");

            return ;
        }
        int N = Integer.parseInt(args[0]);
        int matrix1[][] = new int[N][N];
        int matrix2[][] = new int[N][N];
        int SumMatrix[][] = new int[N][N];

        Scanner A1 = new Scanner(System.in);
        System.out.println("enter the value for matrix1 (size"+N+"x"+N+"):");
        for (int i=0;i<N;i++){
            for (int j=0;j<N;j++){
                matrix1[i][j]=A1.nextInt();
            }

        }
        System.out.println("enter the value for matrix2 (size"+N+"x"+N+"):");
        for (int i=0;i<N;i++){
            for (int j=0;j<N;j++){
                matrix2[i][j]=A1.nextInt();
            }

        }
        for (int i=0;i<N;i++) {
            for (int j = 0; j < N; j++) {
                SumMatrix[i][j] = matrix1[i][j] + matrix2[i][j];
                System.out.println(SumMatrix[i][j]);
            }
        }



    }
}



