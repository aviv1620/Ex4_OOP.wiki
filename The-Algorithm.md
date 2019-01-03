Algorithm that play automatic.
if you know hebrew but you have RTL(right to left) problem see the [PlayAutoAlgorithm.docx](https://github.com/aviv1620/Ex4_OOP/tree/master/doc).

<p dir='rtl' align='right'>
מערכת זו אני יסביר ב2 חלקים. הראשון היא עיצוב המחלקות והשני הוא האלגוריתם.
![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/1.jpg)
</p>

# עיצוב  המחלקות של המערכת

![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/2.png)

<p dir='rtl' align='right'>
המשחק רץ על תרד בשם PlayRunnable אשר מקבל כפרמטר משתנה מסוג Boolean אשר אומר לו האם לשחק אוטומטית או על ידי העכבר. תהליכון(thread) זה נוצר על ידי MyFrame ונקרא כאשר לוחצים על הכפתור play manual או PlayAuto. למידע נוסף יש את הדיאגרמה של הפרויקט. במידה והמשתנה הוא false התרד יריץ אלגוריתם אשר מקבל את כל הנתונים במשחק ויחזיר זווית אליה השחקן צריך ללכת. במידה וערך של משתנה זה הוא true הזווית תהיה פשוט מהנקודה בא העכבר נמצא. האלגוריתם יחשב בפונקציה סטטית execute אשר נמצאת במחלקת PlayAuto. במחלקה זו יהיו כול הפונקציות הקשורות לאלגוריתם והיא תקרא גם לפונקציות  העושות Dijkstra. פונקציות אלה נלקחו מהאתר baeldung.com.נכתב 


![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/3.png)

אני הוספתי בעצמי עוד 2 משתנים למחלקה Node בהם אני ישתמש. הראשון הוא flag האומר אם הנקודה היא נקודה שאני צריך להגיע עליה או לא. השני זה הנקודה במיקום על המפה.
</p>
# האלגוריתם

![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/4.png)

<p dir='rtl' align='right'>
באלגוריתם זה אני הולך לשלוח את Me אל הפרי הכי קרוב או אל הפקמן הכי קרוב. האלגוריתם מחשב מרחק של המסלול הכולל ולא רק דיסטנס בין 2 נקודות. הדרך בא Me יודע איך לעקוף את הקירות היא בכך שהוא עובר דרך צמתים המובילים אותו אל הפרי. חישוב המסלול דרך צמתים יתבצע על ידי דייקסטרה. אני יכתוב את האלגוריתם המייצר את הצמתים. לאחר מכן אני יעבור על כול הצמתים עליהם אני צריך להגיע וישלח את Me לצומת הכי קרוב. בקוד ה-java התבספו שיפורים שאינם מפועים בפסאודו קוד שהם: עקיפת הרוחות, ציור נקודות על המפה, ציור קווים על המפה והתחשבות במקרה קצה בוא קופסא חורגת מגבולות הלוח. עקיפת הרוחות תתבצע על ידי ריבוע אותו אני יצייר על הרוח. 
</p>

pseudo code:
execute(game):

1.	nodes[*] = makeNodes(game)
2.	nodes[*] = calculateShortestPathFromSource(nodes[*],nodes[0]) //nodes[0] is Me.
3.	double distance = ∞
4.	double angle;
5.	for(i = 0 to size(Nodes))
a.	if(nodes[i].flag)
i.	if(nodes[i].distance < distance )
1.	distance = nodes[i].distance
2.	angle = azimute(game.me, firstPoint(Nodes[i]) )
6.	return angle



![map game](https://raw.githubusercontent.com/aviv1620/Ex4_OOP/master/doc/data/5.png)

