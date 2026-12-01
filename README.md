# OOP2026

## 목차
1. [1주차 - 1~4](#homework1)
2. [2주차 - 5~8](#homework5)
3. [3주차 - 9~11](#homework9)
4. [4주차 - 13~14](#homework13)
5. [5주차 - 15](#homework15)
6. [6주차 - 16](#homework16)

---

https://drive.google.com/open?id=1Axmj5sCgHwMKalN_4J5sSMNLaU7z30y2y-uXn6oQTjQ

1주차 - 1~4
	
### Homework1
```Java
public class Main {
	public static void main(String []args){
		int i, j;
        
		for(i = 1; i <= 10; i++) {
			for(j = 1; j <= i; j++) {
				System.out.print("#");
			}
			System.out.println("");
		}
		System.out.println("");
        
        for (i = 10; i >= 1; i--) {
        	for (j = 1; j <= i; j++) {
            	System.out.print("#");
			}
            System.out.println();
		}
    	System.out.println();
        
		for(i = 1; i <= 10; i++) {
			for(j = 1; j <= 10-i; j++) {
				System.out.print(" ");
			}
			for(j = 1; j <= i; j++) {
				System.out.print("#");
			}
			System.out.println();
		}
		System.out.println();
        
        for(i = 10; i >= 1; i--) {
			for(j = 1; j <= 10 - i; j++) {
				System.out.print(" ");
			}
			for(j = 1; j <= i; j++) {
				System.out.print("#");
			}
            System.out.println();
		}
		System.out.println();
	}
}
```
<img width="1626" height="848" alt="image" src="https://github.com/user-attachments/assets/88a7dbac-691e-40da-8801-5b163be8da5e" />


### Homework2
```Java
public class Main {
  public static void main(String[] args) {
    int f1 = 0;
    int f2 = 1;
    
	System.out.print(f1 + " " + f2 + " ");

    for (int i = 3; i <= 20; i += 1) {
	    int f3 = f1 + f2;
        System.out.print(f3 + " ");
		
        f1 = f2;
        f2 = f3;
        }
	}
}
```
<img width="1627" height="398" alt="image" src="https://github.com/user-attachments/assets/bc892195-3d8b-4261-8928-0986f4c937a0" />


### Homework3
```Java
public class Main {
	public static void main(String[] args) {
		double a = 1;
		double b = 1;
        double c;
        double result;
		
		for (int i = 3; i <= 20; i ++) {
			c = a + b;
            result = c / b;
            String resultS = String.format("%.9f", result);
            
            System.out.println((int)c + "/" + (int)b + " = " + resultS);
            
            a = b;
            b = c;
		}
	}
}
```
<img width="1628" height="411" alt="image" src="https://github.com/user-attachments/assets/71026245-3b91-4c3b-959b-2ebf63b76650" />


### Homework4
```Java
public class Main {
	public static void main(String[] args) {
    
		for (int i = 1; i <= 9; i++) {
			for (int j = 1; j <= 9; j++) {
				System.out.print(i + "*" + j + "=" + i*j + " ");
			}
            System.out.println();
		}
	}
}
```
<img width="1627" height="336" alt="image" src="https://github.com/user-attachments/assets/43dca2b3-666f-43b5-aff5-dbae41517753" />



2주차 - 5~9
	
### Homework5
```Java
public class Main {
  public static void main(String[] args) {
    double sum = 0.0;
    int sign = 1;
    
    for (int i = 1; i <= 10000; i+=2) {
	    sum += sign * (4.0 / i);
	    sign = -sign;
		}
  	System.out.println(sum);
	}
}
```
<img width="1627" height="536" alt="image" src="https://github.com/user-attachments/assets/a465afc6-d12e-4c9b-9ef5-3e7e88b0ee3b" />


### Homework6
```Java
public class Main {
	public static void main(String[] args) {
    
		int binomial[][] = new int[10][10];
        
        for (int i = 0; i < 10; i++) {
        	
        	binomial[i][0] = 1;
            binomial[i][i] = 1;
            
        	for (int j = 1; j < i; j++) {
            	binomial[i][j] = binomial[i-1][j-1] + binomial[i-1][j];
            }
        }
        
        for (int i = 0; i < 10; i++) {
			for (int j = 0; j <= i; j++) {
            	System.out.print(binomial[i][j] + " ");
            }
            System.out.println();
        }
	}
}
```
<img width="1624" height="426" alt="스크린샷 2026-09-08 155352" src="https://github.com/user-attachments/assets/e7975215-33c5-4b80-9c51-ff0742290b8b" />


### Homework7
```Java
public class Main {
	public static void main(String[] args) {
    
		int data[] = new int[20];
        
        for(int i=0; i<20; i++) {
            data[i]=(int)(Math.random()*100);
        }
        for(int i=0; i<20; i++) {
            System.out.print(data[i] + " ");
        }
        System.out.println();
        
        
        for (int i = 0; i < 19; i++) {
            int min = i;
            
			for (int j = i+1; j < 20; j++) {
            	if (data[j] < data[min]) {
                    min = j;
                }
            }
            
            int temp = data[i];
            data[i] = data[min];
            data[min] = temp;
        }
        
        for (int i = 0; i < 20; i++) {
            System.out.print(data[i] + " ");
        }
        System.out.println();
	}
}
```
<img width="1534" height="606" alt="image" src="https://github.com/user-attachments/assets/056c1a1e-6299-47ed-b7ee-31797583bfe7" />

### Homework8
```Java
public class Main {
	public static void main(String[] args) {
	    
		int score[][] = new int[30][6];
        
        for (int i = 0; i <= 29; i++) {
        	for (int j = 0; j < 5; j++) {
        		score[i][j] = (int)(Math.random() * 101);
        	}
        	score[i][0] = i+1;
        	
        	score[i][5] = score[i][1] + score[i][2] +score[i][3] +score[i][4];
        }
        for (int i = 0; i < 30; i++) {
        	for (int j = 0; j < 5; j++) {
        		System.out.print(score[i][j] + "\t");
        	}
        	System.out.println();
        }
	}
}
```
<img width="1047" height="488" alt="image" src="https://github.com/user-attachments/assets/14f4bb6c-afcd-45c1-9872-1430dbb1e541" />



>3주차 - 9~11,13
	
### Homework9
```Java
package jihang;
import java.util.Scanner;

public class Main {
	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);

		System.out.print("수 입력: ");
		int num = scanner.nextInt();
		int quot;
		int[] result = new int[15];
		int i = 0;
		
		while(true) {
			quot = num / 2;
			result[i] = num % 2;
			i++; 
			
			num = quot;
			
			if (quot == 0) {
				break;
			}
		}
		
		for (i = 0; i < 15; i++) {
			System.out.print(result[14-i] + " ");
		}
		
	}
}


```
<img width="1176" height="616" alt="image" src="https://github.com/user-attachments/assets/60356526-0432-4566-a961-ac1b4b0e587b" />


### Homework10
```Java
package hello;

public class hello {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int array_count, max_value, bin_size, display_scale, hist_size;
		if(args.length !=4)
			return;
		array_count = Integer.parseInt(args[0]);
		max_value = Integer.parseInt(args[1]);
		bin_size = Integer.parseInt(args[2]);
		display_scale = Integer.parseInt(args[3]);
		hist_size = max_value/bin_size;
		
		int[] arr = new int[array_count];
		int[] hist = new int[hist_size];
		for (int i=0; i<array_count; i++) {
			arr[i] = (int) (Math.random()*max_value);
		}
		for (int i=0; i<array_count; i++) {
			System.out.print(arr[i] + " ");  
		}
		System.out.println();  
		
		for (int i=0; i<array_count; i++) {
			hist[arr[i]/bin_size]++;
		}
		for (int i=0; i<hist_size; i++) {
			int start = i * bin_size;
			int end = start + bin_size -1;
			if (end > max_value-1) end = max_value -1;
			System.out.printf("%3d~%-3d ", start, end);
			
			int stars = hist[i] / display_scale;
			for (int j = 0; j < stars; j++) {
				System.out.print("#");
			}
			System.out.println();
		}
		System.out.println();  
	}
}


```
<img width="1412" height="893" alt="image" src="https://github.com/user-attachments/assets/35b05daa-8107-4f7d-bc3b-22941799969c" />


### Homework11
```Java
package hello;
import java.util.Arrays;

public class hello {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		if (args.length != 1) {
            return;
        }

        int array_count = Integer.parseInt(args[0]);
        int[] arr = new int[array_count];

        for (int i = 0; i < array_count; i++) {
            arr[i] = (int) (Math.random() * 100) + 1;
        }

        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();

        double sum = 0;
        for (int i = 0; i < array_count; i++) {
            sum += arr[i];
        }
        double arithmetic = sum / array_count;

        double prod = 1;
        for (int i = 0; i < array_count; i++) {
            prod *= arr[i];
        }
        double geometric = Math.pow(prod, 1.0 / array_count);

        double invSum = 0;
        for (int i = 0; i < array_count; i++) {
            invSum += 1.0 / arr[i];
        }
        double harmonic = array_count / invSum;

        int[] sorted = Arrays.copyOf(arr, array_count);
        Arrays.sort(sorted);
        double median;
        if (array_count % 2 == 1) {
            median = sorted[array_count / 2];
        } else {
            median = (sorted[array_count / 2 - 1] + sorted[array_count / 2]) / 2.0;
        }

        System.out.printf("arithmetic mean = %f\n", arithmetic);
        System.out.printf("geometric mean = %f\n", geometric);
        System.out.printf("harmonic mean = %f\n", harmonic);
        System.out.printf("median = %f\n", median);
    }
}


```
<img width="1416" height="893" alt="image" src="https://github.com/user-attachments/assets/a6056e5e-c75e-4a6b-9b36-e76d10a41f6e" />


### Homework13
```Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        while(scanner.hasNextLine()) {
            String inputString = scanner.nextLine().trim();
            
            if (inputString.isEmpty()) continue;
            if (inputString.equalsIgnoreCase("exit")) {
                break;
            }
            
            String[] arrOfStr = inputString.split(" "); 
            
            try {
                double result = 0;
                
                if (arrOfStr.length == 3) {
                    double num1 = Double.parseDouble(arrOfStr[0]);
                    String op1 = arrOfStr[1];
                    double num2 = Double.parseDouble(arrOfStr[2]);
                    
                    result = calculate(num1, op1, num2);
                    System.out.println("결과: " + result);
                } 
                else if (arrOfStr.length == 5) {
                    double num1 = Double.parseDouble(arrOfStr[0]);
                    String op1 = arrOfStr[1];
                    double num2 = Double.parseDouble(arrOfStr[2]);
                    String op2 = arrOfStr[3];
                    double num3 = Double.parseDouble(arrOfStr[4]);
                    
                    // 왼쪽부터 차례대로 계산
                    double tempResult = calculate(num1, op1, num2);
                    result = calculate(tempResult, op2, num3);
                    
                    System.out.println("결과: " + result);
                } else {
                    System.out.println("에러- 형식 x");
                }
                
            } catch (NumberFormatException e) {
                System.out.println("에러- 숫자가 아닌 값");
            } catch (Exception e) {
                System.out.println("에러- 오류");
            }
        }
        scanner.close();
    }
    
    public static double calculate(double n1, String op, double n2) {
        if (op.equals("#")) {
            op = "*";
        }
        
        switch (op) {
            case "+":
                return n1 + n2;
            case "-":
                return n1 - n2;
            case "*":
                return n1 * n2;
            case "/":
                if (n2 == 0) {
                    System.out.println("오류- 0 나누기");
                    return 0;
                }
                return n1 / n2;
            default:
                System.out.println("지원하지 않는 연산자:" + op);
                return 0;
        }
    }
}
```
<img width="1619" height="955" alt="image" src="https://github.com/user-attachments/assets/9f751cd2-3587-4808-bdf0-daa09efb444c" />



### Homework14
```Java
package hello;

import java.util.*;
import java.lang.*;
import java.io.*;

public class Maths {
    public static void main(String[] args) {
        int array_count, max_value, bin_size, display_scale, hist_size;
  if(args.length !=4)
   return;
  array_count = Integer.parseInt(args[0]);
  max_value = Integer.parseInt(args[1]);
  bin_size = Integer.parseInt(args[2]);
  display_scale = Integer.parseInt(args[3]);
  hist_size = max_value/bin_size;

  int[] arr = new int[array_count];
  int[] hist = new int[hist_size];
  for (int i=0; i<array_count; i++) {
   arr[i] = (int) (Math.random()*max_value);
  }
  for (int i=0; i<array_count; i++) {
   System.out.print(arr[i] + " ");
  }
  System.out.println();

  for (int i=0; i<array_count; i++) {
   hist[arr[i]/bin_size]++;
  }
  for (int i=0; i<hist_size; i++) {
   int start = i * bin_size;
   int end = start + bin_size -1;
   if (end > max_value-1) end = max_value -1;
   System.out.printf("%3d~%-3d ", start, end);

   int stars = hist[i] / display_scale;
   for (int j = 0; j < stars; j++) {
    System.out.print("#");
   }
   System.out.println();
  }
  System.out.println();

        for (int i = 0; i < array_count; i++) {
            arr[i] = (int) (Math.random() * 100) + 1;
        }

        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();

        double sum = 0;
        for (int i = 0; i < array_count; i++) {
            sum += arr[i];
        }
        double arithmetic = sum / array_count;

        double prod = 1;
        for (int i = 0; i < array_count; i++) {
            prod *= arr[i];
        }
        double geometric = Math.pow(prod, 1.0 / array_count);

        double invSum = 0;
        for (int i = 0; i < array_count; i++) {
            invSum += 1.0 / arr[i];
        }
        double harmonic = array_count / invSum;

        int[] sorted = Arrays.copyOf(arr, array_count);
        Arrays.sort(sorted);
        double median;
        if (array_count % 2 == 1) {
            median = sorted[array_count / 2];
        } else {
            median = (sorted[array_count / 2 - 1] + sorted[array_count / 2]) / 2.0;
        }

        System.out.printf("arithmetic mean = %f\n", arithmetic);
        System.out.printf("geometric mean = %f\n", geometric);
        System.out.printf("harmonic mean = %f\n", harmonic);
        System.out.printf("median = %f\n", median);

    }
}
```
<img width="1438" height="916" alt="image" src="https://github.com/user-attachments/assets/a949ff4a-5c7f-4564-967f-e5b3a28749bd" />



### Homework15
```Java
package OE;

import java.util.random.*;


class Numbers {
	int num[];
	
	Numbers(int num[]) {
		this.num = num;
	}
	
	
	double getTotal() {
		double sum = 0;
		for (int i = 0; i < num.length; i++) {
			sum += num[i];
		}
		return sum;
	}
	
	double getArithmaticMean() {
		return getTotal()/num.length;
	}
	
	
	double getGeometricMean() {
		int array_count = num.length, value_count = 0;
		double log_total = 0;
		
		for(int i = 0; i < array_count; i++) {
			if(num[i] != 0) {
				log_total += Math.log(num[i]);
				value_count += 1;
			}
		}
		return Math.exp(log_total/value_count);
	}
	
	
	double getHarmonicMean() {
		double har_total = 0;
		int array_count = num.length, value_count  = 0;
		
		for(int i = 0; i < array_count; i++) {
			if(num[i] != 0) {
				har_total = har_total + (1.0 / num[i]);
				value_count += 1;
			}
		}
		return value_count / har_total;
	}
	
	
	double getCenter() {
		int array_count = num.length, change = 0;
		double center = 0;
		
		for (int i = 1; i < array_count; i++) {
			if (num[i-1] > num[i]) {
				change = num[i-1];
				num[i-1] = num[i];
				num[i] = change;
				
				i = 0;
			}
		} 
		if(num.length % 2 == 0) {
			center = (num[num.length / 2 - 1] + num[(num.length / 2)]) / 2.0;
		} else {
			center = num[num.length / 2];
		}
		return center;
	}
	
	
	void sorting() {
		System.out.printf("\nsorting...\n");
		
		int change = 0;
		
		for (int i = 1; i < num.length; i++) {
			if (num[i-1] > num[i]) {
				change = num[i-1];
				num[i-1] = num[i];
				num[i] = change;
				
				i = 0;
			}
		}
		
		System.out.printf("100 : ");
		
		for (int i = 0; i < num.length; i++) {
			System.out.printf("%d ", num[i]);
		}
		
		System.out.printf("\n\n");
	}
	
	
	void drawHistogram(int start, int end, int binCount, int scale) {
		int[] array_data = new int[end];
		int[] array_Dosu = new int[(end + binCount - 1)/binCount];
		
		int range = ( end / binCount - 1 )/ binCount, index = 0, lastMax = 0;
		
		for (int i=0; i<array_data.length; i++) {
			array_data[i] = (int)(Math.random()*end);
			index = array_data[i] / binCount;
			array_Dosu[index]++;
		}
		
		for (int i = 0; i < (end + binCount - 1)/ binCount; i++) {
			if (i == ( (end + binCount - 1) / binCount) - 1 ){
				lastMax = end;
			} else {
				lastMax = binCount * (i+1) -1;
			}
			System.out.printf("%8d ~ %-10d", 0 + binCount * i, lastMax);
			for (int j = 0; j < array_Dosu[i] / scale; j++) {
				System.out.print("#");
			}
			System.out.println();
		}
	}
	
	
	void display() {
		System.out.printf("%3d :", num.length);		
		
		for(int i=0; i<num.length; i++) 
			System.out.printf("%3d ", num[i]);
			System.out.println();
	}
}


public class Frequency {
	public static void main(String[] args) {
		// 변수와 배열 선언
		int size = 100;
		int data[] = new int [size];
		
		
		// data[]에 랜덤값 100개 생성
		for (int i = 0; i < size; i++) {
			data[i] = (int)(Math.random()*100);
		}
		Numbers obj = new Numbers(data);
		
		obj.display();
		
		obj.sorting();
		
		System.out.printf("Arithmetic Mean : %5.2f\n\n", obj.getArithmaticMean()); 
	
		System.out.printf("Geometric Mean : %5.2f\n\n", obj.getGeometricMean());
		
		System.out.printf("Harmonic Mean : %5.2f\n\n", obj.getHarmonicMean());
		
		System.out.printf("Center Value : %5.2f\n\n", obj.getCenter());
		
		System.out.println();
		
		obj.drawHistogram(0,100,10, 1);

		
	}
}
```
<img width="1482" height="917" alt="image" src="https://github.com/user-attachments/assets/b92d8b56-1621-42ce-8b3a-d8881a6aaae7" />



### Homework16
```Java

```
