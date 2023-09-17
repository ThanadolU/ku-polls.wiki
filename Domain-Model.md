# Description: 

The model that I want to implement is Vote model which have responsibility in check that User has voted for that question already.

# Domain Model:

![KU-Polls drawio](https://github.com/ThanadolU/ku-polls/assets/90590580/f6d6ca0d-5ea4-4435-ad59-35a0564c4085)

# Models Code
```py
class Vote(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    choice = models.ForeignKey(Choice, on_delete=models.CASCADE)

    @property
    def question(self):
        return self.choice.question
```