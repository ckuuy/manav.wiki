import java.util.Scanner;
public class Main {
    public static void main(String[] args) {

        double armut,elma,domates,muz,patlican,tutar;

        Scanner inp=new Scanner(System.in);
                System.out.print("kaç kg armut aldınız ?");
                armut=inp.nextDouble();
                System.out.print("kaç kg elma aldınız ?");
                elma=inp.nextDouble();
                System.out.print("kaç kg domates aldınız ?");
                domates=inp.nextDouble();
                System.out.print("kaç kg muz aldınız ?");
                muz=inp.nextDouble();
                System.out.print("kaç kg patlıcan aldınız ?");
                patlican=inp.nextDouble();

                tutar=((armut*2.14)+(elma*3.67)+(domates*1.11)+(muz*0.95)+(patlican*5.00));

        System.out.print("Ödemeniz gereken tutar:"+tutar);
