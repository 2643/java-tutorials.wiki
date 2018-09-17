# What is Object Oriented Programming?
The two most common ways of looking at code are both Procedurally and Object Oriented.  When programming most beginners look at their code in a procedural way.  Time flows forward and events pass by one by one.  For example:  You wake up in the morning, get out of bed, brush your teeth, shower, dress, eat breakfast, and then go to school.  These activities can be modeled using procedural software because you know the order of the events, you can write code to do each thing and string them together one after another.  

Another way of looking at the world is as object-oriented.  The objects with which you might interact with may include a sibling and a cat.  Each of these objects comes equipped with its own behavior, while some of the interactions between them may be predictable.  Sibling pets cat causing a purring behavior.  Or sibling accidentally steps on cat causing a screeching meow behavior.   In a world of objects, new arrangements of behavior emerge naturally. You don’t have to explicitly write code for the sibling_steps_on_cat procedure; all you need is a sibling object that takes steps and a cat object that does not like being stepped on. Put these two objects into a room together and unanticipated combinations of behavior will appear.  Object-oriented design requires that you shift from thinking of the world as a collection of predefined procedures to modeling the world as a group of objects that communicate with each other via a series of messages being passed back and forth. [fn1](#fn1)

## Introduction to classes, objects and methods
Java is an Object Oriented Programming (OOP) Language.   OOP is a style of programming that focuses on using objects to design and build software applications.	Programmers use the object oriented paradigm because the proper use of objects make it easier to build, maintain and update applications.  

### Classes vs Objects
An object is an instance of a class and a class is a program-code-template used for creating objects.  Often referred to as the blueprint of objects.  Classes and object names should be nouns like Person, Vehicle or Robot.  As a programmer you code a class that defines methods (definitions of behaviors) and attributes (definitions of variables).  Methods get invoked in response to messages and messages are transferred between objects.

For example to code a robot class with no attributes or methods would be just a generic object.  With no attributes or behaviors like an object of nothing.  Although, it is a Java object it has some attributes that it has inherited from the Object class that it’s based on like an object ID.  It has also inherited methods like toString that print out the class name and object ID.  The following example demonstrates that an empty class inherits the behaviors of a default Java object.

```java
public class Robot {
}
```
To demonstrate instantiation of a couple of robot objects from this simple Robot class.

```java
public class RobotWorld {

	public static void main(String[] args) {
		System.out.println("Welcome to robot world!");
		
                // Instantiating first robot object
		Robot firstRobotObject = new Robot();
		printRobotInfo(firstRobotObject);
		
                // Instantiating another robot different object using the same class
		Robot secondRobotObject = new Robot();
		printRobotInfo(secondRobotObject);
		
	}
	
	private static void printRobotInfo(Robot robot) {
		System.out.println("\nRobot object ID: " + robot);
	}

}
```
This code produces the following console output.
```
Welcome to robot world!

Robot object ID: com.team2643.tutorial.oop.Robot@6a6824be

Robot object ID: com.team2643.tutorial.oop.Robot@5c8da962
```
Note that the robot object ID is different for each robot firstRobotObject is 6a6824b3 and secondRobotObject is 5c8da962 these identifiers show two different objects instantiated from the same Robot class.

### The Constructor Method
To add some attributes to this robot for example “name” we would need to add a data attribute to the class and a constructor method defining the name of the Robot object.   A constructor is a special method in a class used to create an object.  Any method that has the same name as the class is called a constructor.   For example:

```java
public class Robot {
	private String name = "";
	
        /**
         * Constructor method
         * Used to create or construct the robot object.
         * Note: Another way of saying constructing an object is instantiating an object.
         * This constructor requires a robot to be instantiated with a name.
         **/
	public Robot(String name) {
		this.name = name;
	}

}
```
The constructor method is used to construct the object.  This constructor instantiates the object with a name for the robot object. The name is then a private attribute of the object.  The name identifies the robot object and cannot be changed.  Therefore, the name is "encapsulated" in the object because there is no way for any other object to send a message to this object to change it.  This is what is referred to as encapsulation in object oriented programming. Encapsulation is a valuable tool allowing the programming to control attributes and how they change inside the object.

### Private and Public Methods
Methods are added to the class to get the object to do an action.  Methods are typically verbs like walk, get and find   For example if the robot object wants to move forward along the x axis we would add a method called moveForward passing a distance of how far forward to move from the current location.  For this robot object other objects will want to know what the name is for a robot to identify the robot.  Therefore, it would be valuable to allow other objects to get the name, but not change the name.  Therefore, you will create two methods.  One method will be marked as "public" so that other objects have the ability to get the robot's name.  Another method will be created as "private" to only allow setting the name inside the class and only inside the robot class.  Here's an example demonstrating public and private methods.

```java
public class Robot {
        // private access to name variable encapsulating it in the object
	private String name = "";
	
	public Robot(String name) {
                // Uses the private method to set the robot's name
                // to make the code more readable
		setName(name);
	}

        /**
         * Provide's ability for other objects to get the robot 
         * object's name to easily identify the robot.
         * 
         **/
	public String getName() {
		return name;
	}

	private void setName(String name) {
		this.name = name;
	}

}
```

To demonstrate lack of access on a private method.  Here's code that attempts to use the setName private method.

```java
public class RobotWorld {

	public static void main(String[] args) {
		System.out.println("Welcome to robot world!");
		
		Robot firstRobotObject = new Robot("C-3PO");
		printRobotInfo(firstRobotObject);
		
		Robot secondRobotObject = new Robot("R2-D2");
		printRobotInfo(secondRobotObject);
		
                // invalid method call which will cause a compile error
		secondRobotObject.setName("New Name");
		
	}
	
	private static void printRobotInfo(Robot robot) {
		System.out.println("\nRobot object ID: " + robot);
		System.out.println("Robot name: " + robot.getName());
	}

}
```
This code produces the following compile error
```
Exception in thread "main" java.lang.Error: Unresolved compilation problem: 
	The method setName(String) from the type Robot is not visible

	at com.team2643.tutorial.oop.RobotWorld.main(RobotWorld.java:14)
```
Fixing the above main method in the robot world produces the following output in the console
```
Welcome to robot world!

Robot object ID: com.team2643.tutorial.oop.Robot@6a6824be
Robot name: C-3PO

Robot object ID: com.team2643.tutorial.oop.Robot@5c8da962
Robot name: R2-D2
```

### Introduction to Encapsulation
Now we will encapsulate a new object inside our robot object to identify the robot's location on a two dimensional plane.  The best object to store this data is the java.awt.Point object.  The robot will send messages to this object about location changes and this object will keep track of these location changes.  The following update to our robot class shows the location variable being set to the default point object which defaults to [x=0,y=0] as illustrated in the console output below.

```java
import java.awt.Point;

public class Robot {
	private String name = "";
	private Point location = new Point();
	
	public Robot(String name) {
		setName(name);
	}

	public String getName() {
		return name;
	}
	
	public Point getLocation() {
		return location;
	}

	private void setName(String name) {
		this.name = name;
	}

}
```
Now that we have a location variable we can start to add movement methods (behaviors of object) like moveForward and moveBackward. Notice how the move logic is encapsulated in a private method.  This makes it easier to keep the code "DRY" (Don't Repeat Yourself).  Duplicate code is error prone and a higher chance of introducing bugs.  Combining logic into a single method also makes it easier to maintain the code as will be demonstrated as we continue to extend functionality on the private "move" method.

```java
public class Robot {
	private String name = "";
	private Point location = new Point();
	
	public Robot(String name) {
		setName(name);
	}
	
	public void moveForward(Integer distance) {
		move(distance);
	}
	
	public void moveBackward(Integer distance) {
		move(-distance);
	}
		
	public Point getLocation() {
		return location;
	}

	public String getName() {
		return name;
	}

	private void setName(String name) {
		this.name = name;
	}
	
        /**
         * Only allows robot to move forward and backward on y-axis
         **/
	private void move(Integer distance) {
		Integer y = getLocation().y + distance;
		getLocation().move(getLocation().x, y);
	}

}
```

At this point the robot object can only move forward and backward on the y-axis. To extend this further so that the robot can move anywhere on a 2D plane, we will introduce a Direction object and encapsulate that as a direction variable in the robot class.  The Direction object is a special data type object called an enum data type.  The "enum" keyword is short for Enumeration, which serves the purpose of representing a group of named constants in a programming language.  The following example shows the four directions on a compass.

```java
public enum Direction {
	NORTH,
	EAST,
	SOUTH,
	WEST
}
```
### Introduction to Enums
Note the enum keyword in place of class.  An enum is like a class that extends java.lang.Enum which extends from java.lang.Object instead of extending directly from java.lang.Object like using the class key word to create the object blueprint. Enum's work great for java switch statements.  A switch statement is a logic statement in Java that simplifies the complexity behind a large if-else if-else statement.  For example this is useful for the private move method shown below.

```java
	private void move(Integer distance) {
		Integer x, y = 0;
		switch(getDirection()) {
			case NORTH :
				y = getLocation().y + distance;
				getLocation().move(getLocation().x, y);
				break;
			case EAST :
				x = getLocation().x - distance;
				getLocation().move(x, getLocation().y);
				break;			
			case SOUTH :
				y = getLocation().y - distance;
				getLocation().move(getLocation().x, y);
				break;			
			case WEST :
				x = getLocation().x + distance;
				getLocation().move(x, getLocation().y);
				break;			
		}
	}
```
Now the robot can move anywhere on the 2D plane.  Here's the code and console output from the robot world.
```java
public class RobotWorld {

	public static void main(String[] args) {
		System.out.println("Welcome to robot world!");
		
		Robot firstRobotObject = new Robot("C-3PO");
		printRobotInfo(firstRobotObject);
		firstRobotObject.moveForward(100);
		firstRobotObject.setDirection(Direction.EAST);
		firstRobotObject.moveForward(50);
		printRobotInfo(firstRobotObject);
		
		Robot secondRobotObject = new Robot("R2-D2");
		printRobotInfo(secondRobotObject);
		secondRobotObject.moveBackward(50);
		secondRobotObject.setDirection(Direction.WEST);
		secondRobotObject.moveForward(100);
		printRobotInfo(secondRobotObject);
	}
	
	private static void printRobotInfo(Robot robot) {
		System.out.println("\nRobot object ID: " + robot);
		System.out.println("Robot name: " + robot.getName());
		System.out.println("Robot location: [x=" + robot.getLocation().x + ",y=" + robot.getLocation().y + "]");
		System.out.println("Robot direction: " + robot.getDirection());
	}

}
```
```
Welcome to robot world!

Robot object ID: com.team2643.tutorial.oop.Robot@2c13da15
Robot name: C-3PO
Robot location: [x=0,y=0]
Robot direction: NORTH

Robot object ID: com.team2643.tutorial.oop.Robot@2c13da15
Robot name: C-3PO
Robot location: [x=-50,y=100]
Robot direction: EAST

Robot object ID: com.team2643.tutorial.oop.Robot@77556fd
Robot name: R2-D2
Robot location: [x=0,y=0]
Robot direction: NORTH

Robot object ID: com.team2643.tutorial.oop.Robot@77556fd
Robot name: R2-D2
Robot location: [x=100,y=-50]
Robot direction: WEST
```
## Introduction to Polymorphism
Now to teach one of the great features of object oriented programming referred to as **polymorphism**.  This is just a fancy word for a feature of a programming that allows routines to use variables of different types at different times.  To understand this statement let me illustrate polymorphism as a way to remove the switch statement by using this feature of object orientation.  It simplifies the methods in the robot object.  As you will notice every method has a body of only one line of code.  Doesn't get more simpler than that!  Yes you are creating other objects, but you are really sepearating out the concerns between each object allowing the objects to interact with each other properly during run time.  The first step is to create a "Motion" interface and then to create directional motion classes like "NorthernMotion" for northern motion that implement the methods defined in the "Motion" interface.  Note an interface is a reference type in Java. It is similar to class. It is a collection of methods with no implementation defining the methods or behaviors of the classes that implement the interface.  When a class implements an interface it inherits all of the methods defined in the interface and implements them specific to the class.  The following example should help you understand this better:

Motion Interface
```java
import java.awt.Point;

/**
 * Notice the "interface" keyword to define the interface Motion
 **/
public interface Motion {
        // Note: definitions of methods, but no implementation
	public Point move(Point point, Integer distance);
	public Direction getDirection();
}

```
Now implement the Motion interface for the four directional objects.  Here's the SouthernMotion class as an example.
```java
import java.awt.Point;

public class SouthernMotion implements Motion {

	@Override
	public Point move(Point point, Integer distance) {
		Integer y = point.y - distance;
		point.move(point.x, y);
		return point;
	}

	@Override
	public Direction getDirection() {
		return Direction.SOUTH;
	}

}
```
notice the move method implements the logic specific to a robot that is moving in the southern direction.  The same class exists for all other directions but is adjusted according to that specific direction.  Now the Robot class can be changed to the following.  Notice the private move method is no longer a complex switch statement, but instead just calls the move method of the motion class simplifying the implementation of the robot class.
```java
public class Robot {
	private String name = "";
	private Point location = new Point();
	private Motion motion = new NorthernMotion();
	
	public Robot(String name) {
		setName(name);
	}
	
	public void moveForward(Integer distance) {
		move(distance);
	}
	
	public void moveBackward(Integer distance) {
		move(-distance);
	}
	
	public Direction getDirection() {
		return this.motion.getDirection();
	}
	
	public void setNorthernMotion() {
		this.motion = new NorthernMotion();
	}
	
	public void setSouthernMotion() {
		this.motion = new SouthernMotion();
	}
	
	public void setEasternMotion() {
		this.motion = new EasternMotion();
	}
	
	public void setWesternMotion() {
		this.motion = new WesternMotion();
	}
		
	public Point getLocation() {
		return location;
	}

	public String getName() {
		return name;
	}

	private void setName(String name) {
		this.name = name;
	}
	
	private void move(Integer distance) {
		motion.move(this.location, distance);
	}
}
```
## Conclusion
When programming a robot you are dealing more with objects then procedures.  So leveraging object oriented programming you don't have to predict the exact procedure that will work for the success of the robot challenge.  Instead you can create a robot object that interacts with other objects to overcome the challenges without having to predict the exact sequence of events for success.  


`#fn1`: Metz, Sandi. Practical Object-Oriented Design: An Agile Primer Using Ruby (p. 1). Pearson Education. Kindle Edition.