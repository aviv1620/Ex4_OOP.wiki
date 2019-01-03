Algorithm that play automatic.
if you know hebrew but you have RTL(right to left) problem see the [PlayAutoAlgorithm.docx](https://github.com/aviv1620/Ex4_OOP/tree/master/doc).

<p dir='rtl' align='right'>
מערכת זו אני יסביר ב2 חלקים. הראשון היא עיצוב המחלקות והשני הוא האלגוריתם.

![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/1.jpg)
</p>

# עיצוב  המחלקות של המערכת

![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/2.png)

<p dir='rtl' align='right'>
המשחק רץ על תרד בשם PlayRunnable אשר מקבל כפרמטר משתנה מסוג Boolean אשר אומר לו האם לשחק אוטומטית או על ידי העכבר. תהליכון(thread) זה נוצר על ידי MyFrame ונקרא כאשר לוחצים על הכפתור play manual או PlayAuto. למידע נוסף יש את הדיאגרמה של הפרויקט. במידה והמשתנה הוא false התרד יריץ אלגוריתם אשר מקבל את כל הנתונים במשחק ויחזיר זווית אליה השחקן צריך ללכת. במידה וערך של משתנה זה הוא true הזווית תהיה פשוט מהנקודה בא העכבר נמצא. האלגוריתם יחשב בפונקציה סטטית execute אשר נמצאת במחלקת PlayAuto. במחלקה זו יהיו כול הפונקציות הקשורות לאלגוריתם והיא תקרא גם לפונקציות  העושות Dijkstra. פונקציות אלה נלקחו מהאתר baeldung.com.


![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/3.png)

<p dir='rtl' align='right'>
אני הוספתי בעצמי עוד 2 משתנים למחלקה Node בהם אני ישתמש. הראשון הוא flag האומר אם הנקודה היא נקודה שאני צריך להגיע עליה או לא. השני זה הנקודה במיקום על המפה.
</p>

# האלגוריתם

![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/4.png)

<p dir='rtl' align='right'>
באלגוריתם זה אני הולך לשלוח את Me אל הפרי הכי קרוב או אל הפקמן הכי קרוב. האלגוריתם מחשב מרחק של המסלול הכולל ולא רק דיסטנס בין 2 נקודות. הדרך בא Me יודע איך לעקוף את הקירות היא בכך שהוא עובר דרך צמתים המובילים אותו אל הפרי. חישוב המסלול דרך צמתים יתבצע על ידי דייקסטרה. אני יכתוב את האלגוריתם המייצר את הצמתים. לאחר מכן אני יעבור על כול הצמתים עליהם אני צריך להגיע וישלח את Me לצומת הכי קרוב. בקוד ה-java התבספו שיפורים שאינם מפועים בפסאודו קוד שהם: עקיפת הרוחות, ציור נקודות על המפה, ציור קווים על המפה והתחשבות במקרה קצה בוא קופסא חורגת מגבולות הלוח. עקיפת הרוחות תתבצע על ידי ריבוע אותו אני יצייר על הרוח. 
</p>
pseudo code:

```
execute(game):

1.nodes[*] = makeNodes(game)
2.nodes[*] = calculateShortestPathFromSource(nodes[*],nodes[0]) //nodes[0] is Me.
3.double distance = ∞
4.double angle;
5.for(i = 0 to size(Nodes))
	a.if(nodes[i].flag)
		i.if(nodes[i].distance < distance )
			1.distance = nodes[i].distance
			2.angle = azimute(game.me, firstPoint(Nodes[i]) )
6.return angle

```

<p dir='rtl' align='right'>
מחזיר את הנקודה הכי קרובה ליה הפקמן צריך ללכת.
</p>

```
firstPoint(node):

1.if(node. getShortestPath().size() > 1)
	a.return node. getShortestPath().get(1).point
2.else
	a.return node.point

```

<p dir='rtl' align='right'>
בונה את הצמתים. אני יקח אתגר לצייר את הצמתים על המפה כדי שאני יוכל לבדוק שהפונקציה עובדת. הציור על המפה במשחק יקרה רק על ידי הפעלת ציאט.
</p>

```
makeNodes(game):
1.nodes[*]; // build dynamic array
2.buildNodes(nodes[*],game)
3.removeBoxNodes(nodes[*],game)
4.destinationNodes(nodes [*],game)

```

<p dir='rtl' align='right'>
בנה את כול הצמתים גם אם הם על קיר. נוריד אותם בפונקציה אחר-כך.
</p>

```
buildNodes(nodes[*],game):

1.i = 0
2.nodes[i] = new Node(“me”, false, game.me) //(name,flag,point)
3.//builde node to any fruit
  while(fruit = game. iteratorFruit())
	a.nodes[i++] = new Node(“fruit”, true, fruit)
4.//builde node to any packmen
  while(packmen = game. iteratorPackmen ())
	a.nodes[i++] = new Node(“packmen”, true, packmen)
5.//builde 4 nodes to any box
  while(box = game.iteratorBox ())
	a.Point = (left - 1, top - 1)
	b.nodes[i++] = new Node(“box”, false, Point)
	c.Point = (right + 1, top - 1)
	d.nodes[i++] = new Node(“box”, false, Point)
	e.Point = (right + 1, buttom + 1)
	f.nodes[i++] = new Node(“box”, false, Point)
	g.Point = (left - 1, buttom + 1)
	h.nodes[i++] = new Node(“box”, false, Point)

```

<p dir='rtl' align='right'>
מסיר צמתים הנמצאים בתוך הקירות כי Me לא יכול להגיע אליהם.
</p>

```
removeBoxNodes(nodes[*],game):

1.for(i = 0 to size(nodes))
	a.while(box = game.iteratorBox ())
		i.if( box.left < nodes[i].x < box.right && box.top < nodes[i].y < box. buttom)
			1.remove(nodes[i--])

```

<p dir='rtl' align='right'>
מחבר את הצמתים
</p>

```
destinationNodes(nodes[*],game):
1.for(i = 0 to size(nodes))
	a.for(j = 0 to size(nodes))
		i.if(!isBoxMiddle(nodes[i].point, nodes[j].point,game))
			1.nodes[i]. addDestination(nodes[j], distance(nodes[i], nodes[j]))))

```

<p dir='rtl' align='right'>
בודק האם יש קופסא באמצע. עובד לפי גאומטריה אנליטית. יש לשים לב שבקורדינציות פולריות ציר x וציר y מתחלפים.
</p>

```
isBoxMiddle(pA,pB,game):
```
![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/5.png)

