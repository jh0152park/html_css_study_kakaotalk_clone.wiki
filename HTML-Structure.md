# <!DOCTYPE html>
First of all, `html` file have to start withs `<!DOCTYPE html>`. It's kind of duty and every html file first line is have to be this.

Every browsers(chrome, edge, firefox, safari, whatever) do not say anything even without `<!DOCTYPE !html>` but, It's mandatory. Because It's make sure our browsers to know it's not a txt file, it's html file.

# <html></html>
Every codes are to be html code between `<html>` tag and `</html>` tag.

In addition the `lang` attribute mean is `language', and it's helpful to browser know which language is main language at our html or web site.

# Head and Body
## Head
Define the environment and setup our html code and it's invisible to user. (title, etc...)

## Meta Tag
Meta tag is kind of extra informations like description or charset etc...

### Description
Description is literally shown description about our html code.

`Netflix - Watch TV Shows Online, Watch Movies Online` is title of html code and below thing is description!


![image](https://user-images.githubusercontent.com/118165975/235940842-7e752c4d-2301-417f-98b1-2d8b8f2d6734.png)


### Charset
Charset mean is character setting, so it's explain to browser about the way of rendering our html code.


## Body
Displayed every contents(visible) to user.


# Structure Example
```
<!DOCTYPE html>
<html lang="kr">
    <head>
        <title>HTML Example</title>
        <meta charset="utf-8-sig" />
        <meta name="description" content="This is my website!"/>
    </head>
    <body>
        <h1>Hello, World!</h1>
        <img src="https://mblogthumb-phinf.pstatic.net/MjAxODEwMTZfNDEg/MDAxNTM5Njk4NjU0NDkz.an41kaSsj1dogdOpJaK8_H2q73KalyWOJZv5NMujGkog.1AFVrk1O-AFzGi1CrbhbALsdEw6r-jLHgBt2IDz19YAg.JPEG.duckyworld/20181010_214248.jpg?type=w800">
    </body>
</html>
```