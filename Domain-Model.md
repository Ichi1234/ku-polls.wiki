## Iteration 1 & 2 Domain Model

![Iteration 1 & 2 model diagram](https://github.com/Ichi1234/ku-polls/blob/main/diagrams/iteration1_model_diagram.png)

## Iteration 3 Domain Model

![Iteration 3 model diagram](https://github.com/Ichi1234/ku-polls/blob/main/diagrams/iteration3_model_diagram.png)

```py
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return choice.vote_set.count()
                                                                     
```
This method uses the count method in vote_set to count the number of votes
