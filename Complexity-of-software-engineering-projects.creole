Systems too complex for one person to understand and remember everything about them.

* Large organizations' IT systems
* Software embedded in cars, satellites, etc.
* ... ?

= Example: CULearn =
CULearn is a customized implementation of Moodle, an "off-the-shelf" learning environment.
Moodle is a web application that requires a Web server and a relational database.
It uses the classic free/open-source LAMP stack: Linux/Apache/MySQL/PHP. 

Lines of code in Moodle (core):

|=.  Language  .|=.  number of  files  .   |=.   lines of comments  .  |=  .     **lines of code**  . |
| PHP       |                    4,462   |           285,162     |    564,609|
|Javascript  |                   154    |          10,191     |     25,478|
|CSS   |                         223   |           1,895    |      23,375|
|XSD  |                           77    |               4,377 |         20,071|
|XML   |                         133    |               127    |      15,366|
|LESS  |                          25     |              407    |       7,967|
|HTML  |                          46     |               7      |     3,165|
|Perl      |                       2          |       76          |  535|
|MXML   |                          1       |         64       |     404|
|XSLT     |                        2         |      12         |   130|
|SQL        |                      1           |   31           |  92|
|DTD         |                     1            |  0            | 39|
|ActionScript |                    1          |    1          |   33|
|**Total:**            |              5,128   |    302,350  |       ** 661,264** |

To which you have to add third-party libraries (another 500,000 lines of code), but also the database and web server.
This is all reused code, which is fortunately well **tested** and **documented**. 
Moodle also supports plugins, such as the SocialWiki plugin, developed here at Carleton.

(//source for the LOC figures: http://jmuras.com/blog/2013/number-of-lines-of-code-in-moodle-2-6/ //)