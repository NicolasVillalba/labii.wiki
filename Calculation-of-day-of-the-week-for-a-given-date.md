### How to determine the day of the week, given the month, day and year

First a brief explanation: In the Gregorian Calendar, over a period of four hundred years, there are 97 leap years and 303 normal years. Each normal year, the day of January 1 advances by one; for each leap year it advances by two.

As a result, January 1 year N occurs on the same day of the week as January 1 year N + 400. Because the leap year pattern also recurs with a four hundred year cycle, a simple table of four hundred elements, and single modulus, suffices to determine the day of the week (in the Gregorian Calendar)

![day of the week year](https://wikimedia.org/api/rest_v1/media/math/render/svg/c7774cd01c3e98d165f572321870a4b52a1227e6)



Here is a standard method suitable for mental computation:

1. Take the last two digits of the year.
2. Divide by 4, discarding any fraction.
3. Add the day of the month.
4. Add the month's key value: JFM AMJ JAS OND 144 025 036 146
5. Subtract 1 for January or February of a leap year.
6. For a Gregorian date, add 0 for 1900's, 6 for 2000's, 4 for 1700's, 2 for 1800's; for other years, add or subtract multiples of 400.
7. For a Julian date, add 1 for 1700's, and 1 for every additional century you go back.
8. Add the last two digits of the year.
9. Divide by 7 and take the remainder.

[How to Calculate the Day of the Week]
(http://www.wikihow.com/Calculate-the-Day-of-the-Week)

[How to determine the day of the week, given the month, day and year]
(https://cs.uwaterloo.ca/~alopez-o/math-faq/node73.html)

[from wikipedia](https://en.wikipedia.org/wiki/Determination_of_the_day_of_the_week)

[http://blog.artofmemory.com/how-to-calculate-the-day-of-the-week-4203.html](mental memory method)