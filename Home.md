A very common task in every enterprise environment is to make sure that applications installed in production are running and functioning properly. For example, production windows service can go down, can start eating CPU, or might simply never restart after scheduled server patch. It happened to me more than once.

How would you monitor this? Every monitoring program that I looked at was expensive, complex, and naturally required remote access with elevated permissions. Here is a problem with this. In a large enterprise environment, I as a developer understand best how my service should work, but I do not have any access to production environment. Production support folks have access but have no clue about the service. I can schedule a window of time working together with production support to set something up but it has to run locally at the server like an Agent. This way you do not have to worry about remote access.

I wanted something simple and functional, i.e. in case I added some new item to monitor I did not want to schedule new installation. So I came up with a simple console application using MEF that can be started by Windows Scheduler on a timer. In the core of it are just two basic foreach loops and two groups of components, Checks and Actions. The main program simply reads the directory, finds every check component, and runs it, if something falls outside the range specified in the configuration of the component the main program will pass it to the second group - Actions. Therefore the second foreach will loop through every Action taking an action on the alert, like sending an email.

First, is the interfaces for inspecting

<pre>public interface ICheck
{           
    IEnumerable Inspect();
}</pre>

Every component that wants to check on something has to implement Inspect function and will return a list of Alerts, in case check fails.

<pre>[Serializable]
public class Alert
{   
    public string Message { get; set; }   
    public string Source { get; set; }   
    public string StackTrace { get; set; }   
    public string Target { get; set; }   
    public string Status { get; set; }
}</pre>

And every component that takes an action will have to implement PerformAction function.

<pre>public interface IAction
{       
    void PerformAction(IEnumerable messages);
}</pre>

Main program is pretty much a simple loop. MEF will locate two sets of dlls and will call interface functions. What you want to check and how you want to report the Alert is pretty much up to you, and it can change at any time. All you have to do is to drop new components(dlls) into the directory or replace the existing components.
You set a windows scheduler to run every 5 – 10 minutes, and if your windows service goes down you will know about it. You also can create other custom components based on what you need in your enterprise environment.