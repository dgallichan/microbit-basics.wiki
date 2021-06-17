# Wiki editing tips

## Basic formatting
The Wiki is written in a format known as 'markdown' - this uses the '.md' file extension and is an easy way to produce basic text formatting from a simple text file. You can find detailed information on the [different formatting options here](https://confluence.atlassian.com/bitbucketserver/markdown-syntax-guide-776639995.html), but the most useful are probably:

```
# Header1
## Header2
### Header3
*Italic characters* or _Italic characters_, **bold characters** or __bold characters__
```

These come out as:

# Header1
## Header2
### Header3
*Italic characters* or _Italic characters_, **bold characters** or __bold characters__


## Syntax highlighting

You can also create syntax highlighted code snippets. Here's an example of some Python code:

```python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```

