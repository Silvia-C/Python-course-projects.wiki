# Keyword Arguments in functions
`def traduzione(word, *arguments, **keywords):`
    `print("-- How do you say", word, "in Italian?")`
    `print("--hmmm ", word, "...")`
    `for arg in arguments:`
        `print(arg)`
    `print("-" * 40)`
    `for kw in keywords:`
        `print(kw, ":", keywords[kw])`

`traduzione("House", "I think it's 'Casa'",`
           `"I'm pretty sure it's 'Casa'",`
           `House="Casa",`
           `client="Serena C.",`
           `type="Conversation record")'`

`# Keyword args must follow positional args`