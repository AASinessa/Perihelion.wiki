## Admin Layer
***
Business Logic has AdminLayer.cs which contains this functions

````Csharp
public List<AdminUserModel> GetPnedingVeryfictionUsers(){...}
public List<UserDashModel> GetUsers(){...}
public AdminUserModel GetPendigUserById(int id){...}
public List<Group> GetSpecialGroups(){...}
public List<TypeModel> GetTypes(){...}
public List<Coins> GetCoins(){...}
public List<TextValueModel> GetRejectReasons(){...}
public List<DocumentPathModel> GetUserDocumentPathById(int id){...}
public List<TextValueModel> GetClassifiersByType(int id){...}
public List<GroupUsersModel> GetUsersByGroupId(int id){...}
public List<AdminUserModel> GetPnedingVeryfictionUsersByEmail(string email){...}
public List<UserBlockHistory> GetUserBlockUnblockHist(string email){...}
public List<AdminUserModel> GetUserByEmail(string email){...}
public void ApproveUserVerification(ApproveModel model){...}
public void SetUserToGroup(UserGroupModel model){...}
public void UpdateUserToGroup(UserGroupModel model){...}
public void RejectUserVerification(RejectModel model){...}
public void CreateUserGroup(Group model){...}
public void CreateType(TypeModel model){...}
public void CreateReason(ReasonClassifierModel model){...}
public void BlockUser(BlockUserModel model){...}
public void SetFee(FeeModel model){...}
public void CreateArticle(ArticleModel model){...}
public void EditArticle(ArticleModel model){...}
public void CreateEmailTemplate(EmailTplModel tpl){...}
public void EditEmailTemplate(EmailTplModel tpl){...}
public List<QuestionModel> GetQuestionTypes(){...}
public List<QuestionModel> GetTextsByType(){...}
public List<ArticleModel> GetQuestionsByType(int id){...}
public List<ArticleModel> GetArticleByUrlName(string url){...}
public List<MailDbModel> GetMailTemplates(){...}
public EmailTplModel GetEmailTplById(int id){...}
````