Advanced settings
-----------------

Jira StopWatch has a couple of extra goodies, that can be enabled through the settings dialog. Some of them are pretty obvious, but some need a bit of explanation.

#### Save timer states on program exit

By default, when Jira StopWatch is closed all your timers will be reset. However you have two other options:

* **Save current timetracking, pause active timer** When Jira StopWatch is closed, the recorded time on all timers will be remembered, and the next time you start StopWatch, the time will be available.
* **Save current timetracking, active timer resumes** As before, when Jira StopWatch is closed, the recorded time on all timers will be remembered. In addition, the active timer will still record. So if you start StopWatch 2 hours later, an additional 2 hours will be added to the active timer. This is very useful, if your work requires you to sometimes restart your computer or for some other reason you need to close StopWatch, but you still want to record your working hours.

#### Pause timer on session lock

This is somewhat the same timer functionality as above, only it describes behaviour when you choose to lock your desktop (eg. if you are going for lunch break).

#### How to post your worklog comment

Jira distinguishes between the comments added as a normal part of the conversation and comments added to a worklog. They show up differently on an issue page. Here you can choose what should happen with the comment, that you write, when submitting the recorded time.

#### State changes when pressing play

This feature enables you to change the state of an issue to "in progress" when pressing play on a timer.

You can add a number of commands here, separated by newline. The commands should equal the text on the buttons of your issue pages. Examples:

* In progress
* Start progress
* Feedback completed

When you press play on an issue timer, StopWatch will query the issue (through the Jira API) to see if any of the above commands are currently available. If one of them are, it will be sent.

Example: You have just received a newly created task and added it to StopWatch. On the Jira page, the status is **Open**. You then click the play button. If you refresh the Jira page, the status will now be **In progress**.

![](img/settings.png)
