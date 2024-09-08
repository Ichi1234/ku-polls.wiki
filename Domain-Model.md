## Iteration 1 & 2 Domain Model
![iteration1_model_diagram](https://github.com/user-attachments/assets/de7afae3-5cff-4dea-88bc-36439ec97716)


## Iteration 3 Domain Model
![iteration3_model_diagram](https://github.com/user-attachments/assets/e924ad9a-d05f-415e-b3a6-126165165141)


```py
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return choice.vote_set.count()
                                                                     
```
This method uses the count method in vote_set to count the number of votes
