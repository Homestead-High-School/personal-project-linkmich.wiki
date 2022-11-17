Welcome to the personal-project-linkmich wiki!

#### Day 1: 
#### [Link](https://www.youtube.com/watch?v=5o3fMLPY7qY) Watched the first 40 seconds of the video, but mostly started the template and figured out what all I want to use | Got a very in depth tutorial which will give me everything I need to have an intro to swing. (this vid [Link](https://www.youtube.com/watch?v=Kmgo00avvEw))
#### --------------------------------------------------------------------------------------------------------------------------------------------
#### Got a very in depth tutorial which will give me everything I need to have an intro to swing. (this vid [Link](https://www.youtube.com/watch?v=Kmgo00avvEw))
--------------------------------------------------------------------------------------------------------------------------------------------
Day 2: 
import javax.swing.JFrame;
Frames
Creates a window that’s a (Graphical User Interface)

JFrame frame = new JFrame() //Creates a frame however its not visible yet
frame.setSize(800,600); //set’s x and y (800, 600 are tetris pixels)
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE); //When you hit the x button it doesn’t actually close by default normally hide on close
frame.setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE); //When you hit the x button it doesn’t do anything on close
frame.setDefaultCloseOperation(JFrame.HIDE_ON_CLOSE); //Default, hides the window but doesn’t actually close the window

frame.setTitle(“Tetris”); //Sets the title of the window
frame.setVisible(true); //Makes the frame visible
--------------------------------------------------------------------------------------------------------------------------------------------
Day 3:
import javax.swing.ImageIcon;
import java.awt.Color;

frame.setResizeable(false) // Makes the window not resizeable also can’t be full screened 
//Requires a downloaded image in the folder
ImageIcon image = new ImageIcon(“logo.png”); // Creates an image icon
frame.setIconImage(image.getImage()); // changes the image in the top right corner
frame.getContentPane().setBackground(Color.black); // changes background color

//Have a parent class and the JFrame extends the class
import javax.swing.JFrame;
import javax.swing.ImageIcon;
import java.awt.Color;
public class MyFrame extends JFrame { 

	MyFrame(){

this.setSize(800,600);
this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
this.setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
this.setDefaultCloseOperation(JFrame.HIDE_ON_CLOSE);

this.setResizable(false) 
ImageIcon image = new ImageIcon(“logo.png”);
this.setIconImage(image.getImage());
this.getContentPane().setBackground(Color.black);
import javax.swing.ImageIcon;
import java.awt.Color;

frame.setResizeable(false) // Makes the window not resizeable also can’t be full screened 
//Requires a downloaded image in the folder
ImageIcon image = new ImageIcon(“logo.png”); // Creates an image icon
frame.setIconImage(image.getImage()); // changes the image in the top right corner
frame.getContentPane().setBackground(Color.black); // changes background color

//Have a parent class and the JFrame extends the class
import javax.swing.JFrame;
import javax.swing.ImageIcon;
import java.awt.Color;
public class MyFrame extends JFrame { 

	MyFrame(){

this.setSize(800,600);
this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
this.setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
this.setDefaultCloseOperation(JFrame.HIDE_ON_CLOSE);

this.setResizable(false) 
ImageIcon image = new ImageIcon(“logo.png”);
this.setIconImage(image.getImage());
this.getContentPane().setBackground(Color.black);
--------------------------------------------------------------------------------------------------------------------------------------------
Day 4:
import java.awt.Color;
import java.awt.Font;

import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.border.Border;

// In Main
MyFrame myFrame = new MyFrame();

# //Labels
//JLabel = a GUI display area for a string of text, an image, or both
//First create a frame

ImageIcon image = new ImageIcon("tetris.png") // Adds an image and if it's part of the file that's all that's required
Border border = BorderFactory.createLineBorder(Color.red,3);
JLabel label = new JLabel();
label.setText("@Mack bozo");
label.setIcon(image);
label.setHorizontalTextPosition(JLabel.CENTER); // Sets the horizontal text position LEFT,CENTER,RIGHT
label.setVerticalTextPosition(JLabel.TOP); //Sets the vertical text position to TOP, MIDDLE, BOTTOM
label.setForeGround(Color.red); // Sets the font color
label.setFont(new Font("MV Boli", Font.PLAIN,20); // Set the font of text, Sets the type of font (plain), sets the size
label.setIconTextGap(-25); // Set gap of text to image
label.setBackGround(Color.black); //set background color
label.setOpaque(true); // Similar to setVisible (actually changes the color)


// Both ways work
JLabel label = new JLabel("@Mack bozo"); //Inside the () is the set text

Jframe frame = new Jframe();
frame.setDefaultCloseOperation(Jframe.EXIT_ON_CLOSE);
frame.setSize(800,600);
frame.setVisible(true);
frame.add(label);

--------------------------------------------------------------------------------------------------------------------------------------------
Day 5:
import java.awt.Color;
import java.awt.Font;

import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.border.Border;

label.setBorder(border);
label.setVerticalAlignment(JLabel.CENTER); //set vertical position of icon+text within label
label.setHorizontalAlignment(JLabel.CENTER); //set horizontal position of icon+text within label even with moving frame size
//label.setBounds(0, 0, 250, 250); //x, y, width, height white space outside stays in the same place even with moving frame size

//frame.setLayout(null);
frame.pack() //Sets the frame to the size of the label, but doesn't get changed with the moving frame size first add all components then do pack cuz otherwise it'll be an empty window

--------------------------------------------------------------------------------------------------------------------------------------------
Day 6:
import java.awt.Color;
import java.awt.Font;

import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.border.Border;
import javax.swing.JPanel;

ImageIcon icon = new ImageIcon("tetris.png");

JLabel label = new JLabel();
label.setText("Hi");
label.setIcon(icon);
label.setVerticalAlignment(JLabel.TOP); //Moves to the top within the container (moves to the top left of the red section)
label.setHorizontalAlignment(JLabel.RIGHT); //Moves to the top right corner of the container (red box)
label.setBounds(0, 0, 75, 75); //x, y, width, height

# Panels
JPanel redPanel = new Jpanel();
redPanel.setBackground(Color.red);
redPanel.setBounds(0, 0, 250, 250); // x, y, width, height
redPanel.setLayout(null);

JPanel bluePanel = new Jpanel();
bluePanel.setBackground(Color.red);
bluePanel.setBounds(250, 0, 250, 250);
bluePanel.setLayout(null);

JPanel greenPanel = new Jpanel();
greenPanel.setBackground(Color.red);
greenPanel.setBounds(500, 250, 250, 250);
greenPanel.setLayout(null);

JFrame frame = new JFrame();
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
frame.setLayout(null);
frame.setSize(600,800);
frame.setVisible(true);
redPanel.add(label);
frame.add(redPanel);
frame.add(bluePanel);
frame.add(greenPanel);

# Buttons
import java.awt.Color;
import java.awt.Font;

import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.border.Border;
import javax.swing.JPanel;
import javax.swing.JButton;
import java.awt.event.ActionListener;

//Main
MyFrame frame = new MyFrame();
// Class MyFrame
public class MyFrame extends JFrame{
JButton button;
public MyFrame() {

Image icon = new ImageIcon("start.png");


button = new JButton();
button.setBounds(100, 100, 250, 100) //x, y, width, height
button.addActionListener(e -> System.out.println("Fortnite"));
button.setText("Start");
button.setFocusable(false);//Gets rid of the box around the button
button.setIcon(icon);
button.setHorizontalTextPosition(JButton.CENTER);
button.setVerticalTextPosition(JButton.BOTTOM);
button.setFont(new Font("Comic sans", FONT.BOLD, 25));
button.setIconTextGap(-15);

this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
this.setLayout(null);
this.setSize(600,800);
this.setVisible(true);
this.add(button);

}
--------------------------------------------------------------------------------------------------------------------------------------------
Week 1 Reflection: 
Biggest Roadblock: Understanding Java Swing

Description: I'm using a tutorial to learn Swing and create tetris in java

On track level ( 1 - 5):
2, I thought I would begin coding the Tetris part and be done with the tutorial but I'm only about 1/4 through the tutorial

--------------------------------------------------------------------------------------------------------------------------------------------
Day 7: 
import java.awt.Color;
import java.awt.Font;

import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.border.Border;
import javax.swing.JPanel;
import javax.swing.JButton;
import java.awt.event.ActionListener;

JLabel label; //Outside the constructor


//Inside the constructor {
ImageIcon icon2 = new ImageIcon("tetris.png"); 
label = new JLabel();
label.setIcon(icon2);
label.setBounds(150,250,150,150);
label.setVisable(false);

this.add(label); //adds to frame

}

@Override
public void actionPerformed(ActionEvent e) {
if(e.getSource()==button) {
label.setVisible(true);// clicks button and the label is viable now
}

# Border Layout
Jframe frame = new JFrame();
frame.setDefaultCloseOperatoin(JFrame.EXIT_ON_CLOSE);
frame.setSize(600,800);
frame.setLayout(new BorderLayout(10,10)); // Margins are inside (width, height)
frame.setVisible(true);

Jpanel panel1 = new JPanel();
Jpanel panel2 = new JPanel();
Jpanel panel3 = new JPanel();
Jpanel panel4 = new JPanel();
Jpanel panel5 = new JPanel();

panel1.setBackground(Color.red);
panel2.setBackground(Color.green);
panel3.setBackground(Color.yellow);
panel4.setBackground(Color.magenta);
panel5.setBackground(Color.blue);

panel1.setPreferredSize(new Dimension(100,50)); //(width, height)
panel2.setPreferredSize(new Dimension(50,100));
panel3.setPreferredSize(new Dimension(50,100));
panel4.setPreferredSize(new Dimension(100,100));
panel5.setPreferredSize(new Dimension(100,100));

frame.add(panel1,BorderLayout.NORTH);
frame.add(panel2,BorderLayout.WEST);
frame.add(panel3,BorderLayout.EAST);
frame.add(panel4,BorderLayout.SOUTH);
frame.add(panel5,BorderLayout.CENTER);

#Flow Layout

JFrame frame = new JFrame();
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
frame.setSize(600,800);
frame.setLayout(new FlowLayout(FLowLayout.LEADING,10,10));
frame.add(new JButton("1"));
frame.add(new JButton("2"));
frame.add(new JButton("3"));
frame.add(new JButton("4"));
frame.add(new JButton("5"));
frame.add(new JButton("6"));
frame.add(new JButton("7"));
frame.add(new JButton("8"));
frame.add(new JButton("9"));
frame.setVisible(true);

#Grid Layout
import java.awt.GridLayout

JFrame frame = new JFrame();
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
frame.setSize(600,800);
frame.setLayout(new GridLayout(3,3,0,0));// (rows,cols,HorzSpacing,VertSpacing)
frame.add(new JButton("1"));
frame.add(new JButton("2"));
frame.add(new JButton("3"));
frame.add(new JButton("4"));
frame.add(new JButton("5"));
frame.add(new JButton("6"));
frame.add(new JButton("7"));
frame.add(new JButton("8"));
frame.add(new JButton("9"));

frame.setVisible(true);
--------------------------------------------------------------------------------------------------------------------------------------------
Day 8: 
Started with action listeners to move items around, need to resize image to make it more visible
Start on MouseListener tomorrow 3:34:01
--------------------------------------------------------------------------------------------------------------------------------------------
Day 9:
Tomorrow start on 2D Graphics and 2D Animations 4:11:38
Did MouseListener today hopefully use it to create a start screen
--------------------------------------------------------------------------------------------------------------------------------------------
Day 10:
Started 2D Graphics worked through errors with imports and not proper overrides
Start vid at 4:19:07 tomorrow
--------------------------------------------------------------------------------------------------------------------------------------------
Day 11:
Continued 2D Graphics and made a picture (Cloud, Grass, Sun)
Start vid at 4:24:07 tomorrow
--------------------------------------------------------------------------------------------------------------------------------------------
Day 12:
Created a full image (Cloud, Grass, Sun, Sky, Person) started to make the person move (error with timer)
Start vid at 4:40:27 tomorrow
--------------------------------------------------------------------------------------------------------------------------------------------
Day 13:
Created a full image (Cloud, Grass, Sun, Sky, Person) started to make the person move he moves inside the grass part
Finished vid, going to make a flower method and tree method tomorrow maybe work on the guy moving based on arrow keys or wasd.
--------------------------------------------------------------------------------------------------------------------------------------------
Day 14:
Created a bird() which moves up and down
Tomorrow will work on prezzi
 

