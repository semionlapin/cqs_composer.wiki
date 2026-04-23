Welcome to the cqs_composer wiki!

How to use the tool:

1. Make sure Flutter is installed on your machine
 run  `flutter doctor`. CQS composer is a essentially a flutter project so having flutter on your machine is necessary to run it.
_claude design vesion coming soon_
2. Clone, download the repository to your computer
3. Open terminal in **cqs_composer** folder
4. In terminal run the command `flutter run`, if prompted select the browser where to run the tool. It will open the Web/mobil previewer in your selected browser (chrome recommended)
5. in the **cqs_composer** folder open a second terminal window and run `claude`
6. You can ask use claude to generetate a flow in two ways: 
 **a** - Low token usage -Enter prompt describing the Goal (The "What"): What is the user trying to achieve? 2. The Context (The "Who"): Is this for SME or Retail?The Data (The "Payload"): What specific information needs to be collected, displayed, or edited?)
**b** - High token usage - Past a Figma link of a flow you want to modify followed by a prompt (this requires you to have a Claude Figma plugin)
**a** - any other prompt works
7. Flutter will gnerate you flow using CQS components
8. To generate a new flow firs ask flutter to "clear the previewer"
9. To export the flow ask directly to claude where and in what format (results is not guaranteed)


