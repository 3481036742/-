# -import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;
import java.util.Random;

public class MyFrame extends JFrame implements KeyListener, ActionListener {
int[][] data = new int[4][4];
int score = 0;
JMenuItem item1 = new JMenuItem("经典");
JMenuItem item2 = new JMenuItem("霓虹");
JMenuItem item3 = new JMenuItem("糖果");

public MyFrame() {
initFrame();
initMenu();
initData();
paintView();
this.addKeyListener(this);
setVisible(true);
}

public void initFrame() {
setSize(514, 538);
setLocationRelativeTo(null);
setAlwaysOnTop(true);
setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
setTitle("2048小游戏");
setLayout(null);
}

public void initMenu() {
JMenuBar menuBar = new JMenuBar();
JMenu menu1 = new JMenu("换肤");
menuBar.add(menu1);
menu1.add(item1);
menu1.add(item2);
menu1.add(item3);
item1.addActionListener(this);
item2.addActionListener(this);
item3.addActionListener(this);
setJMenuBar(menuBar);
}

public void initData() {
generatorNum();
generatorNum();
}

public void paintView() {
getContentPane().removeAll();
for (int i = 0; i < 4; i++) {
for (int j = 0; j < 4; j++) {
JLabel image = new JLabel(new ImageIcon("path/to/image" + data[i][j] + ".png"));
image.setBounds(50 + 100 * j, 50 + 100 * i, 100, 100);
getContentPane().add(image);
}
}
JLabel background = new JLabel(new ImageIcon("path/to/background.jpg"));
background.setBounds(40, 40, 420, 420);
getContentPane().add(background);

JLabel scoreLabel = new JLabel("得分:" + score);
scoreLabel.setBounds(50, 20, 100, 20);
getContentPane().add(scoreLabel);

getContentPane().repaint();
}

@Override
public void keyPressed(KeyEvent e) {
int keyCode = e.getKeyCode();
if (keyCode == KeyEvent.VK_LEFT) {
moveToLeft();
generatorNum();
} else if (keyCode == KeyEvent.VK_UP) {
moveToTop();
generatorNum();
} else if (keyCode == KeyEvent.VK_RIGHT) {
moveToRight();
generatorNum();
} else if (keyCode == KeyEvent.VK_DOWN) {
moveToBottom();
generatorNum();
}
paintView();
}

public void moveToLeft() {
for (int i = 0; i < data.length; i++) {
int[] newArr = new int[4];
int index = 0;
for (int x = 0; x < data[i].length; x++) {
if (data[i][x] != 0) {
newArr[index] = data[i][x];
index++;
}
}
data[i] = newArr;
for (int x = 0; x < 3; x++) {
if (data[i][x] == data[i][x + 1]) {
data[i][x] *= 2;
score += data[i][x];
for (int j = x + 1; j < 3; j++) {
data[i][j] = data[i][j + 1];
}
data[i][3] = 0;
}
}
}
}

public void moveToRight() {
reverse2Array();
moveToLeft();
reverse2Array();
}

public void moveToTop() {
anticlockwise();
moveToLeft();
clockwise();
}

public void moveToBottom() {
clockwise();
moveToLeft();
anticlockwise();
}

public void reverse2Array() {
for (int i = 0; i < data.length; i++) {
reverseArray(data[i]);
}
}

public void reverseArray(int[] arr) {
for (int start = 0, end = arr.length - 1; start < end; start++, end--) {
int temp = arr[start];
arr[start] = arr[end];
arr[end] = temp;
}
}

public void clockwise() {
int[][] newArr = new int[4][4];
for (int i = 0; i < 4; i++) {
for (int j = 0; j < 4; j++) {
newArr[j][3 - i] = data[i][j];
}
}
data = newArr;
}

public void anticlockwise() {
int[][] newArr = new int[4][4];
for (int i = 0; i < 4; i++) {
for (int j = 0; j < 4; j++) {
newArr[3 - j][i] = data[i][j];
}
}
data = newArr;
}

public void generatorNum() {
Random r = new Random();
int x, y;
do {
x = r.nextInt(4);
y = r.nextInt(4);
} while (data[x][y] != 0
