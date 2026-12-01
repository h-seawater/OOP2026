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
package C2048;

import java.awt.*;
import java.awt.event.*;
import java.awt.geom.RoundRectangle2D;
import java.util.ArrayList;
import java.util.List;
import javax.swing.*;

public class C2048GUI extends JPanel {
	static final int TILE = 106, GAP = 14, PAD = 24, HEADER = 150;
	static final int BOARD = Game.SIZE * TILE + (Game.SIZE + 1) * GAP;
	static final int W = BOARD + PAD * 2, H = HEADER + BOARD + PAD + 40;

	static final Color BG = new Color(0xfaf8ef);
	static final Color BOARD_BG = new Color(0xbbada0);
	static final Color EMPTY = new Color(0xcdc1b4);
	static final Color DARK_TEXT = new Color(0x776e65);
	static final Color LIGHT_TEXT = new Color(0xf9f6f2);

	static final int SLIDE_MS = 110, POP_MS = 140;

	Game game = new Game();

	long animStart = 0; 
	boolean animating = false;
	Timer timer;

	long gainStart = 0;          
	int gainValue = 0;

	Rectangle newGameBtn, undoBtn, overlayBtn, overlayBtn2;

	C2048GUI() {
		setPreferredSize(new Dimension(W, H));
		setBackground(BG);
		setFocusable(true);

		timer = new Timer(15, e -> {
			long t = System.currentTimeMillis();
			if (animating && t - animStart > SLIDE_MS + POP_MS) animating = false;
			if (!animating && t - gainStart > 700) timer.stop();
			repaint();
		});

		addKeyListener(new KeyAdapter() {
			public void keyPressed(KeyEvent e) {
				handleKey(e.getKeyCode());
			}
		});
		addMouseListener(new MouseAdapter() {
			public void mousePressed(MouseEvent e) {
				handleClick(e.getPoint());
			}
		});
	}


	boolean overlayShown() {
		return (game.won && !game.keepPlaying) || game.isGameOver();
	}

	void handleKey(int key) {
		if (key == KeyEvent.VK_R || key == KeyEvent.VK_N) { newGame(); return; }
		if (key == KeyEvent.VK_U || key == KeyEvent.VK_Z || key == KeyEvent.VK_BACK_SPACE) { undo(); return; }

		if (overlayShown()) {
			if (key == KeyEvent.VK_ENTER || key == KeyEvent.VK_SPACE) {
				if (game.won && !game.keepPlaying) game.keepPlaying = true;
				else newGame();
				repaint();
			}
			return;
		}

		boolean moved;
		switch (key) {
			case KeyEvent.VK_LEFT:  case KeyEvent.VK_A: moved = game.left();  break;
			case KeyEvent.VK_RIGHT: case KeyEvent.VK_D: moved = game.right(); break;
			case KeyEvent.VK_UP:    case KeyEvent.VK_W: moved = game.up();    break;
			case KeyEvent.VK_DOWN:  case KeyEvent.VK_S: moved = game.down();  break;
			default: return;
		}
		if (moved) afterMove();
	}

	void handleClick(Point p) {
		requestFocusInWindow();
		if (newGameBtn != null && newGameBtn.contains(p)) newGame();
		else if (undoBtn != null && undoBtn.contains(p)) undo();
		else if (overlayShown() && overlayBtn != null && overlayBtn.contains(p)) {
			if (game.won && !game.keepPlaying) game.keepPlaying = true;
			else newGame();
			repaint();
		} else if (overlayShown() && overlayBtn2 != null && overlayBtn2.contains(p)) {
			if (game.won && !game.keepPlaying) newGame();
			else undo();
		}
	}

	void afterMove() {
		if (game.lastGain > 0) {
			gainValue = game.lastGain;
			gainStart = System.currentTimeMillis();
		}
		animStart = System.currentTimeMillis();
		animating = true;
		timer.start();
		repaint();
	}

	void newGame() {
		int best = game.bestScore;
		game.init();
		game.bestScore = best;
		animating = false;
		repaint();
	}

	void undo() {
		if (game.undo()) {
			animating = false;
			repaint();
		}
	}


	@Override
	protected void paintComponent(Graphics g0) {
		super.paintComponent(g0);
		Graphics2D g = (Graphics2D) g0;
		g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
		g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

		drawHeader(g);
		drawBoard(g);
		if (overlayShown() && !animating) drawOverlay(g);

		g.setColor(new Color(0xa09588));
		g.setFont(new Font("SansSerif", Font.PLAIN, 13));
		centerText(g, "방향키/WASD: 이동    U: 되돌리기    R: 새 게임", W / 2, H - 22);
	}

	void drawHeader(Graphics2D g) {
		g.setColor(DARK_TEXT);
		g.setFont(new Font("SansSerif", Font.BOLD, 64));
		g.drawString("2048", PAD, PAD + 60);

		g.setFont(new Font("SansSerif", Font.PLAIN, 14));
		g.drawString("같은 숫자를 합쳐 2048을 만드세요!", PAD, PAD + 92);

		int bw = 92, bh = 56, by = PAD;
		int bestX = W - PAD - bw, scoreX = bestX - bw - 8;
		drawScoreBox(g, "SCORE", game.score, scoreX, by, bw, bh);
		drawScoreBox(g, "BEST", game.bestScore, bestX, by, bw, bh);

		long dt = System.currentTimeMillis() - gainStart;
		if (dt < 700 && gainValue > 0) {
			float a = 1f - dt / 700f;
			g.setColor(new Color(119, 110, 101, (int) (a * 230)));
			g.setFont(new Font("SansSerif", Font.BOLD, 20));
			centerText(g, "+" + gainValue, scoreX + bw / 2, (int) (by + 40 - dt / 700f * 40));
		}

		int btnY = by + bh + 12, btnW = 92, btnH = 36;
		newGameBtn = new Rectangle(bestX, btnY, btnW, btnH);
		undoBtn = new Rectangle(scoreX, btnY, btnW, btnH);
		drawButton(g, "새 게임", newGameBtn, true);
		drawButton(g, "되돌리기", undoBtn, game.canUndo);
	}

	void drawScoreBox(Graphics2D g, String label, int v, int x, int y, int w, int h) {
		g.setColor(BOARD_BG);
		g.fill(new RoundRectangle2D.Float(x, y, w, h, 8, 8));
		g.setColor(new Color(0xeee4da));
		g.setFont(new Font("SansSerif", Font.BOLD, 12));
		centerText(g, label, x + w / 2, y + 20);
		g.setColor(Color.WHITE);
		g.setFont(new Font("SansSerif", Font.BOLD, v >= 100000 ? 17 : 22));
		centerText(g, String.valueOf(v), x + w / 2, y + 46);
	}

	void drawButton(Graphics2D g, String text, Rectangle r, boolean enabled) {
		g.setColor(enabled ? new Color(0x8f7a66) : new Color(0xc9bcae));
		g.fill(new RoundRectangle2D.Float(r.x, r.y, r.width, r.height, 8, 8));
		g.setColor(LIGHT_TEXT);
		g.setFont(new Font("SansSerif", Font.BOLD, 14));
		centerText(g, text, r.x + r.width / 2, r.y + r.height / 2 + 5);
	}

	int cellX(double col) { return (int) (PAD + GAP + col * (TILE + GAP)); }
	int cellY(double row) { return (int) (HEADER + GAP + row * (TILE + GAP)); }

	void drawBoard(Graphics2D g) {
		g.setColor(BOARD_BG);
		g.fill(new RoundRectangle2D.Float(PAD, HEADER, BOARD, BOARD, 12, 12));
		for (int i = 0; i < Game.SIZE; i++)
			for (int j = 0; j < Game.SIZE; j++) {
				g.setColor(EMPTY);
				g.fill(new RoundRectangle2D.Float(cellX(j), cellY(i), TILE, TILE, 8, 8));
			}

		long dt = System.currentTimeMillis() - animStart;

		if (animating && dt < SLIDE_MS) {
			double p = easeOut(dt / (double) SLIDE_MS);
			for (int[] s : game.slides) {
				double r = s[0] + (s[2] - s[0]) * p;
				double c = s[1] + (s[3] - s[1]) * p;
				drawTile(g, s[4], cellX(c), cellY(r), 1.0);
			}
			return;
		}


		double pp = animating ? Math.min(1.0, (dt - SLIDE_MS) / (double) POP_MS) : 1.0;
		for (int i = 0; i < Game.SIZE; i++)
			for (int j = 0; j < Game.SIZE; j++) {
				int v = game.value[i][j];
				if (v == 0) continue;
				double scale = 1.0;
				if (animating) {
					if (i == game.spawnRow && j == game.spawnCol) scale = easeOut(pp);
					else if (game.merged[i][j]) scale = 1.0 + 0.18 * Math.sin(pp * Math.PI);
				}
				drawTile(g, v, cellX(j), cellY(i), scale);
			}
	}

	void drawTile(Graphics2D g, int v, int x, int y, double scale) {
		if (scale <= 0.01) return;
		int s = (int) (TILE * scale);
		int ox = x + (TILE - s) / 2, oy = y + (TILE - s) / 2;
		g.setColor(tileColor(v));
		g.fill(new RoundRectangle2D.Float(ox, oy, s, s, 8, 8));

		String text = String.valueOf(v);
		int fs = text.length() <= 2 ? 52 : text.length() == 3 ? 44 : text.length() == 4 ? 36 : 28;
		g.setFont(new Font("SansSerif", Font.BOLD, (int) (fs * scale)));
		g.setColor(v <= 4 ? DARK_TEXT : LIGHT_TEXT);
		FontMetrics fm = g.getFontMetrics();
		g.drawString(text, ox + (s - fm.stringWidth(text)) / 2,
				oy + (s - fm.getHeight()) / 2 + fm.getAscent());
	}

	Color tileColor(int v) {
		switch (v) {
			case 2:    return new Color(0xeee4da);
			case 4:    return new Color(0xede0c8);
			case 8:    return new Color(0xf2b179);
			case 16:   return new Color(0xf59563);
			case 32:   return new Color(0xf67c5f);
			case 64:   return new Color(0xf65e3b);
			case 128:  return new Color(0xedcf72);
			case 256:  return new Color(0xedcc61);
			case 512:  return new Color(0xedc850);
			case 1024: return new Color(0xedc53f);
			case 2048: return new Color(0xedc22e);
			default:   return new Color(0x3c3a32);
		}
	}

	void drawOverlay(Graphics2D g) {
		boolean win = game.won && !game.keepPlaying;
		g.setColor(win ? new Color(237, 194, 46, 150) : new Color(238, 228, 218, 190));
		g.fill(new RoundRectangle2D.Float(PAD, HEADER, BOARD, BOARD, 12, 12));

		int cx = PAD + BOARD / 2, cy = HEADER + BOARD / 2;
		g.setColor(win ? LIGHT_TEXT : DARK_TEXT);
		g.setFont(new Font("SansSerif", Font.BOLD, 54));
		centerText(g, win ? "You Win!" : "Game Over", cx, cy - 30);
		g.setFont(new Font("SansSerif", Font.BOLD, 18));
		centerText(g, "점수 " + game.score + "   ·   최고 타일 " + game.maxTile(), cx, cy + 10);

		int bw = 130, bh = 42, by = cy + 40;
		overlayBtn = new Rectangle(cx - bw - 8, by, bw, bh);
		overlayBtn2 = new Rectangle(cx + 8, by, bw, bh);
		drawButton(g, win ? "계속하기" : "다시 하기", overlayBtn, true);
		drawButton(g, win ? "새 게임" : "되돌리기", overlayBtn2, win || game.canUndo);
	}

	void centerText(Graphics2D g, String s, int cx, int baseline) {
		g.drawString(s, cx - g.getFontMetrics().stringWidth(s) / 2, baseline);
	}

	double easeOut(double t) {
		return 1 - Math.pow(1 - t, 3);
	}

	static class Game {
		static final int SIZE = 4;
		static final int GOAL = 2048;
	
		int value[][] = new int[SIZE][SIZE];
		int score = 0;
		int bestScore = 0;
		int moves = 0;
		int lastGain = 0;            
		boolean won = false;
		boolean keepPlaying = false;
	

		boolean merged[][] = new boolean[SIZE][SIZE];
		int spawnRow = -1, spawnCol = -1;          
		List<int[]> slides = new ArrayList<>();       
	

		int prevValue[][] = new int[SIZE][SIZE];
		int prevScore = 0;
		boolean canUndo = false;
	
		Game() {
			init();
		}
	
		void init() {
			value = new int[SIZE][SIZE];
			merged = new boolean[SIZE][SIZE];
			slides.clear();
			score = 0;
			moves = 0;
			lastGain = 0;
			won = false;
			keepPlaying = false;
			canUndo = false;
			addRandomTile();
			addRandomTile();
			spawnRow = spawnCol = -1;
		}
	
		void addRandomTile() {
			List<int[]> empty = new ArrayList<>();
			for (int i = 0; i < SIZE; i++)
				for (int j = 0; j < SIZE; j++)
					if (value[i][j] == 0) empty.add(new int[] { i, j });
			if (empty.isEmpty()) return;
			int[] cell = empty.get((int) (Math.random() * empty.size()));
			value[cell[0]][cell[1]] = Math.random() < 0.9 ? 2 : 4;
			spawnRow = cell[0];
			spawnCol = cell[1];
		}
	

		int[] slide(int[] line, boolean[] mergedOut, int[] destOut) {
			int[] result = new int[SIZE];
			int pos = 0;
			int last = 0;
			for (int i = 0; i < SIZE; i++) {
				destOut[i] = -1;
				if (line[i] == 0) continue;
				if (last == line[i]) {
					result[pos - 1] = last * 2;
					mergedOut[pos - 1] = true;
					destOut[i] = pos - 1;
					score += last * 2;
					lastGain += last * 2;
					if (last * 2 == GOAL) won = true;
					last = 0;
				} else {
					destOut[i] = pos;
					result[pos++] = line[i];
					last = line[i];
				}
			}
			return result;
		}
	
		boolean move(int dir) {
			int[][] before = copy(value);
			int beforeScore = score;
			merged = new boolean[SIZE][SIZE];
			List<int[]> newSlides = new ArrayList<>();
			lastGain = 0;
	
			for (int k = 0; k < SIZE; k++) {
				int[] line = new int[SIZE];
				for (int t = 0; t < SIZE; t++) {
					int[] p = coord(dir, k, t);
					line[t] = value[p[0]][p[1]];
				}
				boolean[] m = new boolean[SIZE];
				int[] dest = new int[SIZE];
				int[] moved = slide(line, m, dest);
				for (int t = 0; t < SIZE; t++) {
					int[] p = coord(dir, k, t);
					value[p[0]][p[1]] = moved[t];
					merged[p[0]][p[1]] = m[t];
					if (dest[t] >= 0) {
						int[] d = coord(dir, k, dest[t]);
						newSlides.add(new int[] { p[0], p[1], d[0], d[1], line[t] });
					}
				}
			}
	
			if (sameBoard(before, value)) {
				merged = new boolean[SIZE][SIZE];
				lastGain = 0;
				return false;
			}
			slides = newSlides;
			prevValue = before;
			prevScore = beforeScore;
			canUndo = true;
			moves++;
			update();
			return true;
		}
	
		int[] coord(int dir, int k, int t) {
			switch (dir) {
				case 0: return new int[] { k, t };
				case 1: return new int[] { k, SIZE - 1 - t };
				case 2: return new int[] { t, k };
				default: return new int[] { SIZE - 1 - t, k };
			}
		}
	
		void update() {
			addRandomTile();
			if (score > bestScore) bestScore = score;
		}
	
		boolean left()  { return move(0); }
		boolean right() { return move(1); }
		boolean up()    { return move(2); }
		boolean down()  { return move(3); }
	
		boolean undo() {
			if (!canUndo) return false;
			value = prevValue;
			score = prevScore;
			moves--;
			canUndo = false;
			merged = new boolean[SIZE][SIZE];
			slides.clear();
			spawnRow = spawnCol = -1;
			lastGain = 0;
			return true;
		}
	
		boolean isGameOver() {
			for (int i = 0; i < SIZE; i++)
				for (int j = 0; j < SIZE; j++) {
					if (value[i][j] == 0) return false;
					if (j < SIZE - 1 && value[i][j] == value[i][j + 1]) return false;
					if (i < SIZE - 1 && value[i][j] == value[i + 1][j]) return false;
				}
			return true;
		}
	
		int maxTile() {
			int max = 0;
			for (int[] row : value)
				for (int v : row) max = Math.max(max, v);
			return max;
		}
	
		int[][] copy(int[][] src) {
			int[][] dst = new int[SIZE][SIZE];
			for (int i = 0; i < SIZE; i++) dst[i] = src[i].clone();
			return dst;
		}
	
		boolean sameBoard(int[][] a, int[][] b) {
			for (int i = 0; i < SIZE; i++)
				for (int j = 0; j < SIZE; j++)
					if (a[i][j] != b[i][j]) return false;
			return true;
		}
	}

	public static void main(String[] args) {
		SwingUtilities.invokeLater(() -> {
			JFrame f = new JFrame("2048");
			C2048GUI panel = new C2048GUI();
			f.add(panel);
			f.pack();
			f.setResizable(false);
			f.setLocationRelativeTo(null);
			f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
			f.setVisible(true);
			panel.requestFocusInWindow();
		});
	}
}
```
<img width="1170" height="778" alt="image" src="https://github.com/user-attachments/assets/b4860c07-52c2-433f-b293-e81c04f7b52b" />
