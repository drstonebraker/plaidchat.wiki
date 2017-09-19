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
    + TeamViewContainer
      + TeamView*


+ \*TeamView
  + TeamHeaderContainer
    + TeamHeader
      + NewTeamModal
  + TeamChannelIndexContainer
    + TeamChannelIndex
      + NewChannelModal
  + ChannelView
    + ChannelHeaderContainer
      + ChannelHeader
    + ChannelMessageIndexContainer
      + ChannelMessageIndex
        + MessageIndexItem
          + MessageBody
    + NewMessageForm
