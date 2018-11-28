## TEXT

***

This part contains the **_IText_** interface and **_Text_** class.

**_IText_** has this functions...

````Csharp
List<ArticleModel> GetTextsByType(int id);
````

Text class has interface implementation and its own function for questions
````Csharp
public ArticleModel GetQuestionById(int id){...}
````