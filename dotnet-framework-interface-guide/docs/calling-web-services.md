# Calling Web Services

To call a web service, you need a _proxy class_ on the client that exposes the same methods and properties as the web service. The proxy creates the illusion that the web service is present on the client. Client applications create instances of the proxy class, which then communicate with the web service through IIS, using TCP/IP and HTTP/XML protocols.

Microsoft provides a utility called **WSDL.EXE** that queries the metadata (Web Service Definition Language) of a web service and generates C# source code for a matching proxy class.

## The MakeProxy Function

The `MakeProxy` function is provided in the supplied workspace **[DYALOG]\Samples\asp.net\webservices\webservices.dws**.

`MakeProxy` is monadic, and its argument specifies the URL of the web service to which you want to connect. For example, the following expression uses `MakeProxy` to connect to the LoanService sample web service provided with Dyalog .NET:
```apl
      MakeProxy'http://localhost/dyalog.net.{{ version_majmin }}.unicode.64/Loan/Loan.asmx'
```

`MakeProxy` runs the Microsoft utility **WSDL.EXE**, passing the URL to it as an argument. The utility then creates a C# source code file in your current directory that contains the code necessary to create a proxy class. The name of the C# file is the name of the web service (as declared in its header line) followed by the extension **.cs**.

`MakeProxy` then calls the C# compiler to compile this file, creating an assembly with the same name, but with a **.dll** extension, in your current directory. This assembly contains a .NET class of the same name.

**WSDL.EXE** is not part of Windows, but is installed with the [.NET Framework Developer Pack](https://dotnet.microsoft.com/download/dotnet-framework/net481), which is available free of charge from Microsoft. The C# compiler, **CSC.EXE**, is installed with the .NET Framework. `MakeProxy` searches for both tools in the directories where these packages install them; if either tool is installed elsewhere, change `MakeProxy` to look there.

## Using LoanService from Dyalog

The `MakeProxy'http://localhost/dyalog.net.{{ version_majmin }}.unicode.64/Loan/Loan.asmx'` call creates a C# source code file called **LoanService.cs** and an assembly called **LoanService.dll** in your current directory. The name of the proxy class in **LoanService.dll** is `LoanService`.

You use this proxy class in the same way that you use any .NET class. For example:
```apl
      ⎕USING ←,⊂',.\LoanService.dll'
      LN←⎕NEW LoanService
      LN.CalcPayments 100000 20 10 15 2
LoanResult
```

As expected, the result of `CalcPayments` is an object of type `LoanResult`. We will assign this to `LR` and then reference its fields:
```apl
      LR←LN.CalcPayments 100000 20 10 15 2
      LR.Periods
10 11 12 13 14 15 16 17 18 19 20
      LR.InterestRates
2 2.5 3 3.5 4 4.5 5 5.5 6 6.5 7 7.5 8 8.5 9 9.5 10 10.5 ...
      LR.(((⍴InterestRates),⍴Periods)⍴Payments)
920.1345384 844.5907851 781.6836919 728.4970675 682.947 ...
```

The `Payments` field is a vector because it was defined that way. However, as shown above, it is easy to give it the "right" shape.

When you execute the `CalcPayments` method in the proxy class, the class transforms and packages up your arguments into an appropriate SOAP/XML stream, then sends them (using TCP/IP) to the URL that represents the web service wherever that URL is on the internet/intranet. It then decodes the SOAP/XML that comes back, and returns the response as the result of the method.

!!! Info "Information"
    Depending on the speed of your connection, and the logical distance away of the web service itself, calling a web service method can take a significant amount of time irrespective of how much time it takes to execute on its server.

## Using GolfService from Dyalog

The workspace **[DYALOG]\Samples\asp.net\webservices\webservices.dws** contains functions that present a GUI interface to the <code class="language-nonAPL">GolfService</code> web service.

The `GOLF` function accesses <code class="language-nonAPL">GolfService</code> through a proxy class. `GOLF` is called with an argument of `0` or `1`, and creates the proxy class by calling `MakeProxy` the first time it is called in a session and whenever it is called with an argument of `1`. Use `1` if you change the `GolfService` APL code.

!!! Info "Information"
    You cannot make the proxy for <code class="language-nonAPL">GolfService</code> unless the web server class has been compiled on the server. At present, the only way to trigger the compilation of **golf.asmx** into a web service is to visit the page once using your preferred browser, as described in [Writing Web Services](writing-web-services/index.md) and its sub-sections.

The first few lines of the function are listed below. If the argument is `1`, or no proxy class has been made yet in the session, line `[3]` makes the proxy class **GolfService.dll** in the current directory, from the address of the samples that `DyalogWebSite` returns, and keeps its name in the global variable `GOLFDLL`. Otherwise, line `[5]` uses the proxy class made earlier. Line `[7]` defines `⎕USING` to use it, and line `[8]` creates a new instance assigned to `GS`. Line `[9]` calls the `GetCourses` method, which returns a vector of `GolfCourse` objects. The namespace reference array expansion is used to extract the course codes and names from the `Code` and `Name` fields respectively:
```apl
     ∇ GOLF FORCE;F;DLL;COURSES;COURSECODES;N;GS;⎕USING
[1]    :If FORCE≢0
[2]    :OrIf 0=⎕NC'GOLFDLL'
[3]        GOLFDLL←DLL←MakeProxy DyalogWebSite,'/golf/golf.asmx'
[4]    :Else
[5]        DLL←GOLFDLL
[6]    :EndIf
[7]    ⎕USING←'System'(',',DLL)
[8]    GS←⎕NEW GolfService
[9]    COURSECODES COURSES←↓⍉↑GS.GetCourses.(Code Name)
```

[](#golfdialog) shows the user interface provided by `GOLF`. In this example, the user has typed the names of two golfers (one rather more famous than the other).

![Dyalog APL Tee Reservation Service dialog box](img/s-golfservice-reservation-dialogbox.png){ #golfdialog }

When the **Book it!** button is pressed, the `BOOK` callback function is triggered:

```apl
     ∇ BOOK;CCODE;YMD;HOUR;MINUTES;FLAG;NAMES;BOOKING;M
[1]    CCODE←⊃F.COURSE.SelItems/COURSECODES
[2]    YMD←3↑F.DATE.(IDNToDate⊃DateTime)
[3]    HOUR MINUTES←2↑1↓F.TIME.DateTime
[4]    FLAG←1=F.Nearest.State
[5]    NAMES←,¨F.(Name1 Name2 Name3 Name4).Text
[6]    BOOKING←GS.MakeBooking CCODE(⎕NEW DateTime,⊂YMD,HOUR MINUTES 0),FLAG,NAMES
[7]    'M'⎕WC'MsgBox'
[8]    :If BOOKING.OK
[9]        M.Text←'Tee reserved for ',¯2↓⊃,/BOOKING.TeeTime.Players,¨⊂', '
[10]       M.Text,←' at ',BOOKING.Course.Name
[11]       M.Text,←' on ',BOOKING.TeeTime.Time.(ToLongDateString,' at ',ToShortTimeString)
[12]   :Else
[13]       M.Text←BOOKING.(Course.Name,' ',TeeTime.Time.(ToLongDateString,' at ',ToShortTimeString),' ',Message)
[14]   :EndIf
[15]   ⎕DQ'M'
     ∇
```

Line `[6]` calls the `MakeBooking` method of the `GS` object, passing it the data entered by the user. The result, a `Booking` object, is assigned to `BOOKING`. Line `[8]` checks its `OK` field to determine whether the reservation was successful. If it was, lines `[9-11]` display the message box shown in [](#golfconfirmation) – notice how the various fields are extracted and how the `ToLongDateString` and `ToShortTimeString` methods are employed.

![Reservation confirmation message](img/s-golfservice-reservation-confirmation.png){ #golfconfirmation }

When the **Starting Sheet** button is pressed, the `SS` callback function is triggered:
```apl
     ∇ SS;CCODE;YMD;M;SHEET;OK;COURSE;TEETIME;S;DATA;N;TIMES
[1]    CCODE←⊃F.COURSE.SelItems/COURSECODES
[2]    YMD←3↑F.DATE.(IDNToDate⊃DateTime)
[3]    SHEET←GS.GetStartingSheet CCODE(DateTime{⎕NEW ⍺,⊂⊂⍣(82∊⎕DR 1⍴⍵)+⍵}YMD)
[4]    :If SHEET.OK
[5]        DATA←↑(SHEET.Slots).Players
[6]        TIMES←(SHEET.Slots).Time
[7]        'S'⎕WC'Form'('Starting Sheet for ',SHEET.Course.Name,' ',SHEET.Date.ToLongDateString)('Coord' 'Pixel')('Size' 400 480)
[8]        'S.G'⎕WC'Grid'DATA(0 0)(S.Size)
[9]        S.G.RowTitles←TIMES.ToShortTimeString
[10]       S.G.ColTitles←'Player 1' 'Player 2' 'Player 3' 'Player 4'
[11]       S.G.TitleWidth←60
[12]       ⎕DQ'S'
[13]   :Else
[14]       'M'⎕WC'MsgBox'('Starting Sheet for ',SHEET.Course.Name,' ',SHEET.Date.ToLongDateString)('Style' 'Error')
[15]       M.Text←SHEET.Message
[16]       ⎕DQ'M'
[17]   :EndIf
     ∇
```

Line `[3]` calls the `GetStartingSheet` method of the `GS` object. The result, a `StartingSheet` object, is assigned to `SHEET`. Line `[4]` checks its `OK` field to determine whether the call was successful. If it was, lines `[5-12]` display the result in a Grid, as shown in [](#golfgrid).

![Starting Sheet grid](img/s-golfservice-startinggrid.png){ #golfgrid }

## Exploring Web Services

You can use the Workspace Explorer to browse the proxy class associated with a web service in the same way that you can browse any other .NET assembly. The following screenshots show the <code class="language-nonAPL">Metadata</code> for <code class="language-nonAPL">LoanService</code>, loaded from the **LoanService.dll** proxy.

<code class="language-nonAPL">LoanService</code> was written in an APL source file but it appears and behaves the same as any other .NET class.

[](#loanresultstructure) shows the structure of the <code class="language-nonAPL">LoanResult</code> class.

![Structure of the LoanResult class](img/s-loanservice-structure.png){ #loanresultstructure }

In addition to <code class="language-nonAPL">CalcPayments</code>, which was written in an APL source file, there are a large number of other methods that have been inherited from the base class. [](#loanservicemethods) shows the methods exposed by <code class="language-nonAPL">LoanService</code>.

![Methods exposed by LoanService](img/s-loanservice-methods.png){ #loanservicemethods }

## Asynchronous Use

Web services provide both synchronous (client calls the function and waits for a result) and asynchronous operation.

Each method is exposed as a function with the same name (the synchronous version) together with a pair of functions with that name prefixed with `Begin` and `End` respectively.

The `Beginxxx` functions take two additional parameters; a delegate class that represents a callback function, and a state parameter.

To initiate the call, execute the `Beginxxx` method using the standard parameters followed by two objects. The first is an object of type <code class="language-nonAPL">System.AsyncCallback</code>, representing an asynchronous callback, that is, a callback to be invoked when the asynchronous call is complete. The second is an object that is used to supply extra information. See [Using a Callback](#using-a-callback) for information on how callbacks are used. If you are not using a callback, these items should be null object references. You can specify a reference to a null object using the expression [`(⎕NS'')`](../language-reference-guide/system-functions/ns.md). For example, using the <code class="language-nonAPL">LoanService</code> sample:
```apl
      A←LN.BeginCalcPayments 10000 16 10 12 9(⎕NS'')(⎕NS'')
```

The result is an object of type <code class="language-nonAPL">WebClientAsyncResult</code>:
```apl
      A
System.IAsyncResult ⎕CLASS System.Web.Services.Protocols.WebClientAsyncResult
```

Some time later, you call the `Endxxx` method with this object as a parameter. For example:
```apl
      LN.EndCalcPayments A
LoanResult
```

You can execute several asynchronous calls in parallel:
```apl
      A1←LN.BeginCalcPayments 20000 20 10 15 7(⎕NS'')(⎕NS'')
      A2←LN.BeginCalcPayments 30000 10  8 12 3(⎕NS'')(⎕NS'')
```
```apl
      LN.EndCalcPayments A1
LoanResult
```
```apl
      LN.EndCalcPayments A2
LoanResult
```

### Using a Callback

The simple approach described in [Asynchronous Use](#asynchronous-use) is not always practical. If it can take a significant amount of time for the web service to respond, you might prefer to have the system notify you (using a callback function) when the result from the method is available.

The example function `TestAsyncLoan` in the supplied workspace **[DYALOG]\Samples\asp.net\webservices\webservices.dws** shows how you can do this. It is somewhat artificial, but explains the mechanism that is involved.

`TestAsyncLoan` is a convenience function that calls `AsyncLoan` with suitable arguments. `TestAsyncLoan` takes an argument of `1` or `0` that determines whether a proxy class for <code class="language-nonAPL">LoanService</code> is to be built. `AsyncLoan` also builds one if it has not yet done so in the session.
```apl
     ∇ TestAsyncLoan MAKEPROXY
[1]   (⍕MAKEPROXY),' AsyncLoan 10000 10 8 5 3'
[2]   MAKEPROXY AsyncLoan 10000 10 8 5 3
     ∇
```

The `AsyncLoan` function and its callback function `GetLoanResult` are more interesting:
```apl
     ∇ {MAKEPROXY}AsyncLoan ARGS;DLL;SINK;LN;AS;AR
[1]    :If 2≠⎕NC'MAKEPROXY' ⋄ MAKEPROXY←0 ⋄ :EndIf
[2]    :If MAKEPROXY=1
[3]    :OrIf 0=⎕NC'LOANDLL'
[4]        LOANDLL←DLL←MakeProxy DyalogWebSite,'/loan/loan.asmx'
[5]    :Else
[6]        DLL←LOANDLL
[7]    :EndIf
[8]    ⎕USING←'System'(',',DLL)
[9]    LN←⎕NEW LoanService
[10]   AS←⎕NEW System.AsyncCallback,⊂⎕OR'GetLoanResult'
[11]   AR←LN.BeginCalcPayments ARGS,AS,LN
[12]   'AsyncLoan waits for async call to complete'
[13]   :While 0=AR.IsCompleted
[14]       ⍞←'.'
[15]   :EndWhile
     ∇
```
```apl
     ∇ GetLoanResult arg;OBJ;LR;RSLT
[1]    'GetLoanResult callback fires ...'
[2]    OBJ←arg.AsyncState
[3]    LR←OBJ.EndCalcPayments arg
[4]    RSLT←⍉LR.(((⍴InterestRates),(⍴Periods))⍴Payments)
[5]    RSLT←((⊂''),LR.Periods),(LR.InterestRates),[1]RSLT
[6]    'Result is'
[7]    ⎕←RSLT
     ∇
```

The effect of running `TestAsyncLoan` is:
```apl
      TestAsyncLoan 0
0 AsyncLoan 10000 10 8 5 3
AsyncLoan waits for async call to complete
.
GetLoanResult callback fires ...
Result is
      3           3.5          4           4.5         5
 8  117.2957193 119.5805173  121.892753  124.2323442 126.5992001
 9  105.7694035 108.0741442  110.409689  112.7759261 115.1727317
10   96.5607447  98.88586746 101.2451382 103.6384088 106.0655152
```

`AsyncLoan[9]` creates a new instance of the LoanService class called `LN`. The next line creates an object of type <code class="language-nonAPL">System.AsyncCallback</code> called `AS`. This object, which is termed a _delegate_, identifies the callback function that is to be invoked when the asynchronous call to <code class="language-nonAPL">CalcPayments</code> is complete. In this case, the name of the callback function is `GetLoanResult`.

!!! Info "Information"
    `⎕OR` is necessary because the <code class="language-nonAPL">AsyncCallback</code> constructor must be called with a parameter of type <code class="language-nonAPL">System.Object</code>.

`AsyncLoan[11]` calls `BeginCalcPayments` with the parameters for `CalcPayments`, followed by references to `AS` (which identifies the callback) and `LN` (which identifies the object in question). The latter will be in the argument supplied to the `GetLoanResult` callback. `AsyncLoan[13-15]` loop, displaying dots, until the asynchronous call is complete. `GetLoanResult` will be invoked during or immediately after this loop, and will be executed in a different APL thread.

When the `GetLoanResult` callback is invoked, its argument `arg` is an object of type <code class="language-nonAPL">System.Web.Services.Protocols.WebClientAsyncResult</code>. It is a reference to the same object `AR` that was the result returned by `BeginCalcPayments`.

This object has an <code class="language-nonAPL">AsyncState</code> property that references the <code class="language-nonAPL">LoanService</code> object `LN` that was passed as the final parameter to `BeginCalcPayments`. `GetLoanResult[2]` retrieves this object and assigns it to `OBJ`. `GetLoanResult[3]` calls the `EndCalcPayments` method, passing it `arg` as the `AsyncResult` parameter as before. The resulting `LoanResult` object is then formatted and displayed.
