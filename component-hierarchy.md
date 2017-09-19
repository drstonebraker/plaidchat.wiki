+ Root
  + Provider
    + HashRouter
      + App*


+ \*App
  + AuthRoute
    + UserForm // Signup
  + AuthRoute
    + UserForm // Login
  + AuthRoute
  + ProtectedRoute
    + TeamView*


+ \*TeamView
  + TeamHeader
    + NewTeamModal
  + TeamChannelIndex
    + NewChannelModal
  + ChannelView
    + ChannelHeader
    + ChannelMessageIndex
      + MessageIndexItem
        + MessageBody
    + NewMessageForm
