# Python-Studio-S24
Python, Decompile, and more.
# Python Studio S24 — User guide

## Age and responsibility
The creator of this app is not responsible for what you do with it. You are responsible for your use of the app and for any damage or illegal activity resulting from that use. You must be 18 or older to use this app.

## Starting the app and opening Help
At each new start, select ‘I am 18 or older and accept this statement’ and tap Continue to open the editor. On the Galaxy S24, Continue appears above the Android navigation bar.

Tap Help between the programming language and Info in the top bar. Enter a search term such as ‘extensions’ and select a topic. Tap Back to topics to continue browsing with your search text preserved.

## Quick start
Choose File → New and enter this program:

    print("Hello S24!")

Tap Check to check the syntax, then RUN to see the greeting in the console. Tap Close to return to the editor. Choose Save and name the file hello.py.

To change the interface language, open Menu → Help → Taal / Language. Choose Nederlands or English. Python Studio remembers your choice.

## Tabs and recent files
Tap + next to the filename or choose File → New to open an empty tab. From the second file a separate row of tabs appears. Open leave your other tabs. Tap a filename to switch. Swipe horizontally if the names do not match. An asterisk means you still have to save changes. File → Close only closes the active tab. With File → Recent files open your previously opened or saved files again.

## Open, save and share files
On the S24 opens the Android file selector. For example, choose a script from Documents or Downloads. With Save, write the changes directly back to that file. For a new file, select the name and folder first. Use File → Save as... to continue working in a second version.

Example: open hello.py, change the greeting and choose File → Save As... Type evening.py and tap Save. The editor now works in evening.py. Using Menu → Tools → App Files → Export a copy while working in the original file.

Previous local files can be found via Menu → Tools → App Files → Open App File. Save in app folder as... you save a file to the working directory of the app. If you get a write error with a shared file, choose Save as... and select a writable folder. The editor tries to restore your last unsaved work at a restart.

## Python with input
Menu → Examples show 11 categories with 64 examples. Choose Basics → Text input for a program with input. Library examples require the said package. An Android console does not have its own graphic window for GUI examples. Or type:

    naam = input("Hoe heet je? ")
    print("Welkom,", naam)

Tap RUN. When the question appears, type Sam in the input field below the output. Tap Enter. You see Welcome, Sam.

## Run and stop loops
Use this loop to try Stop:

    from time import sleep

    teller = 1
    while True:
        print(teller, flush=True)
        teller += 1
        sleep(1)

Tap RUN. The console shows the next number every second. Tap Stop to end the loop. With Close you return to the editor.

## Edit, Search and Navigate
On the PC, you can right-click in a text field for Select, Copy or Paste All. Ctrl+C and Ctrl+V also work. The editor contains these actions under Edit. In the Pip window, you can copy and paste the buttons.

Undoing your last operation will turn back. Redo the operation. Reset it. With Edit → Search you jump to the next agreement. From the end, the editor will continue searching from the beginning. With Edit → Go to line you jump to a line number.

Example: open the loop preview, choose Edit → Search and type counter. Menu → Tool → Search code → Find the allocation search for an award such as counter = 1. Menu → Tools → Search code → Names in the code shows names from your code. Use Menu → Tools → Search code → Find definition for a Python function that starts with def.

## Settings and keyboard
Open Menu → Settings and choose Editor, Appearance, System, Code Analysis, ChatGPT or Over and Licenses. Via Menu → Terminal settings you will find Screen, Text, Keyboard and Shell. The new terminal settings apply at the next opening. Pylint at Check requires the package pyllint. The Control and Fn volume keys work as pre-fix key for the next letter; Fn with W/S/D/A sends arrow codes to an active process. Choose the text size of the editor and the console separately. Line numbers and Automatic indentation can be turned on or off. Spaces per tab has values 2, 4 and 8. The app saves these choices after a restart.

Example: Choose 2 at Spaces per tab. In the editor, tap an empty line and then tap Tab in the symbols row. The cursor moves two spaces. In the Android app, tap a text field to open your phone's keyboard. In the SDK builder you can edit the package name directly. The Compile SDK field requires a numerical keyboard.

## Terminal and interpreter
Open Menu → Tools → Python interpreter for single Python commands. Type the following line and tap Enter:

    print(6 * 7)

You see 42. Use Terminal for commands that are available as a program on your device. For example, try ls and tap Enter for the contents of the workbook. With CD followed by an existing folder name you switch working folder. At Close, an active console process stops.

## AI chat in the editor
Open your script and choose Menu → AI chat → My AI chat. For example, type: Add a greeting to this program that asks for my name. Keep the rest of it steady. When using ChatGPT online, the app sends your command and the contents of the open file to OpenAI. Use an Internet connection and keep passwords and keys out of the file.

In the case of a code proposal, the editor shows the changes. Tap Apply to take over or cancel them to keep your text. For Python you can also choose Apply + RUN. Then choose Save to save the change. For explanation only, you can ask: "What does the while loop do in this file?"

Choose under Menu → AI chat → Chat settings the desired connection. With Chat account, use the account window in the app when you need to login. Choose Enter Key for your own API key and then Connect. The key will only be available as long as the app is running. With Clear Key, remove it from the session.

The filename at Send indicates which tab is being sent. Online chat remembers the last six questions and answers during this session by open tab. An amendment shows at the top of the explanation and below the differences. Apply checks the original tab and whether the code has changed since then.

Use after Check of RUN **Explain this error**. The chat sets the question with the code of that execution and the last 6000 characters of the notification or console output. Tap Send to share that data.

## Create a Python script
Choose Menu → Tools → Create code → Create Python script. You can start with CSV reader, JSON editor or File Finder. Fill in the fields and tap Generate. The generated Python code appears in the editor.

Example: Choose File Finder, leave the folder on . and enter *.py as search pattern. Generate the script, save it and tap RUN. The output shows which Python files the viewfinder finds. For a CSV reader, the specified database must exist when you run the script.

## Java and XML
Choose a new Java program using the language button at the top. Save this example as Main.java:

    public class Main {
        public static void main(String[] args) {
            System.out.println("Hallo vanuit Java!");
        }
    }

Check uses javac. RUN also needs java. Set up a JDK via the language button → Java JDK setup that is accessible and executable on this device. In a successful performance you can see Hello from Java! in the console.

Open a .xml file to check the XML structure. For example, try:

    <bericht><tekst>Hallo</tekst></bericht>

Tap Check. Then delete the close tag </message> and check again to see the difference.

## Create an Android screen
Choose Menu → Tools → Create code → Create Android screen. Add a greeting with + Text. With + Button a button with the inscription Greetings, choose Show message and fill in Hello! as a message. Tap Generate to create the project. Via Menu → Tool → Create code → Screen files you can view the generated files.

Test the button after you have built and installed the project APK: tap Greet to see the message.

## Building a Java project with Termux
Open Menu → Tools → Android SDK Builder. Create a New Project or choose Open Project. Edit Java opens the source code. Save your changes before exporting the project.

Example: Create a project called MyGreeting. Choose install SDK to export the installation script. Keep it in documents via the Android selector. Open Termux on the same phone and run a single termux setup storage. Enter when Android asks. Then paste the order from the builder in Termux and have the installation completed. Downloading the tools requires the Internet.

Choose Termux APK with the project selected and execute the newly copied command in Termux. Read the output for the progress and the APK path. The included Termux route supports projects with compileSdk 35. BUILD APK in the builder uses the SDK, JDK and Gradle set up there. That route requires that the app can run the tools itself.

## Decompile source code with JADX or Termux
Open Menu > Decompile source code > Choose file. Select an APK such as MyGreeting.apk. Tap Copy Termux command, then Open Termux. Paste the command, press Enter and wait for Klaar (finished). Return to Python Studio and tap View latest result.

JADX reconstructs Java from .apk, .xapk, .apks, .apkm, .aab, .aar, .dex, .jar, .class and .smali files. For Android resources, open the APK and source code submenu under Tools and choose Apktool.

For native code, choose a Windows .exe in PE format or an ELF file such as .so or .o. The result.zip archive contains functies.txt and, when functions are recognized, pseudocode.c and assembly.txt. The pseudocode is a reconstruction. Existing Java, Kotlin, C and C++ source files can be read directly.

## Find and copy the result ZIP
Tap Open file location in the decompiler. A new job puts result.zip in Download/PythonStudio/Decompile-…/decomprimeer. On the S24, press and hold result.zip, open the three-dot menu, choose Copy to and select your destination. Android uses the phone's language for these actions.

Use Open another result ZIP to browse an earlier result. If a new ZIP stays empty, open viewer.log in the parent project folder for details.

## Extract an archive
Open Menu > Decompile source code > Extract archive > Choose Archive. Supported extensions are .zip, .tar, .tar.gz, .tgz, .gz, .apk, .xapk, .apks, .apkm, .aab, .aar, .jar, .whl and .epub.

For example, choose a ZIP containing example/test.txt. After extraction, tap Open file location in the archive screen. The uitgepakt folder contains example/test.txt. Extraction runs on the phone without Termux.

## Pip and Libraries
Open Menu → Packages (Pip). With Search you search the package names of PyPI. The first search retrieves the index; the app saves it for a week. Installed shows the Python packages and versions found in this app. Quick Install contains the 18 names from the example on the S24. Next to a name, tap Install or Update. The installation uses PyPI and requires an Android-compatible version. Type a package name or paste a command like pip install requests. You can also run pip install requests in Terminal. Tap the package field for your regular phone keyboard, or choose a quick button. You can see the version with Pip checking. Install and update use the Internet. Pip gives compatible wheels priority and can also try a build from source code. The construction system and its dependencies must work on Android. The arm64-APK delivers Clang, Clang++, the left, restc, Cargo and the Python headers. At the first installation Python Studio unpacks the build files on the device. The compilers work in the app afterwards. Make, Ninja and pkg-config are available during construction. The app also provides development files for JPEG, PNG, SQLite, zlib and libffi. A package with additional dependencies may require a private library or another building system. For downloads of PyPI or crates.io, the internet remains necessary.

Try colorama: select the quick button, tap Install and wait for . .Pip completed. . Open Menu → Tools → Python interpreter and type:

    import colorama
    print(colorama.__version__)

Example with C code: install xxhash. Open the interpreter and execute import xxhash. With print(xxhash.xxh32(b"abc").hexdigest()) you get 32d153ff. If no suitable wheel is available, Pip will try to build the package on your phone.

Example: For CSV files you can use the included default library immediately:

    import csv
    print(next(csv.reader(["appel,peer"])))

The output is ['apple', 'peer']. You don't have to install a package for this.

## Find an error
Check the spelling of Python code. If you forget the colon behind an if-line, check a syntax error with the line number. Restore the rule and check again:

    aantal = 3
    if aantal > 0:
        print("Op voorraad")

An output error does not appear until RUN. Try print(10 / 0): the console reports ZeroDivisionError. Change 0 to 2 and run again. You see 5.0. FileNotFoundError checks the file name and working directory.

## Choose a language and search the guide
Open Help → Taal / Language and choose System language, Nederlands or English. System language uses Dutch on Dutch-language systems and English otherwise. The guide switches immediately and remembers your choice after a restart.

Search for .exe or compiler to find matching topics. Tap a title to read it, or clear the search to see every topic.

## C and C++ on the phone

Tap the language button above the editor and choose **New C program** or **New C++ program**. **Check** checks the syntax. **RUN** compiles the current file and starts the program in the console. Type input into the console and send it with Enter. Below **Menu > Examples > C** is a program that reads and doubles a number. **Examples > C++** contains a sort preview.

Select **Menu > Settings > C and C++** to change the language default or additional compiler options. The language button menu also contains **C/C++ libraries**. For example, tap **SQLite** to add the left options. These options also apply to subsequent programs and can be modified in Settings. The compiler's on the phone. RUN builds the current source file as a console program.

Under Optimization, choose -O2 to optimize for speed or -Os for size. Debug Symbols adds -g. Treat warnings as errors makes compiler warnings fail the build. For example, turn it on and tap Check to check the current C or C++ file more strictly.

## Share code
With Menu → Share (Share) you share the current text from the editor via an app on your phone. Changes you have to save are also included. With Menu → Pastebin → Copy and open the text on the clipboard and open your Pastebin in the browser. Paste the code into the form and choose the visibility and whether you want to publish.

## Kotlin
Tap the language button and choose **New Kotlin program**. You can open, edit and save your own .kt files. **Check** compiles the current file and displays line numbers in case of errors. **RUN** compiles it and starts the main function in the console. At the first time Python Studio unpacks the included Kotlin/JVM compiler and Java runtime. You can then compile and execute S24 independently, also offline.

    fun main() {
        println("Typ een getal:")
        val getal = readln().toInt()
        println(getal * 2)
    }

Type a number in the console and tap Enter. Stop interrupting the program. Below **Menu → Examples → Kotlin** are also a class, a list and an example with input. RUN executes one Kotlin/JVM source file.

## Unity projects
Choose Menu → Unity projects and select the project folder containing Assets. For example, open Assets/Scripts/Player.cs. Tap Save to write the changes back. Re-open Unity projects to open a second script in your own tab. ChatGPT uses the active tab. Compiling and playing the entire project is done in the Unity Editor.

## Website to app
Choose Menu → Website to app, name the app and enter the HTTPS address. Advertising and trackers are filtered by default on a built-in list of domains. Pop-ups and third-party cookies are blocked. External links in browser allow you to choose whether to open the browser when linking to another domain. JavaScript is available for simple websites. Tap Build and install APK and fix it in Android. In the website app you will find the start page, refresh and the number of blocked requests under Menu. The filters apply within that app.

Under **Additional tabs**, enter one name and address per line, for example `Contact | example.org/contact`. The order of the lines sets the tab order in the APK. **Start** opens the main address. Each tab keeps its own page and navigation history while you switch. Enable **Open last used tab on startup** to start a new session at that tab's configured address.

Use Test website for an example with the same WebView and filter settings. Through My website apps you can re-open a project, choose another icon and rebuild it. After construction, choose Install, Save or Share. Use in the website app Menu → View blockage to allow a domain temporarily or permanently for the current site. Uploads open the Android file chooser. With a direct HTTPS download address, choose the file name and storage.

## Read, edit and convert PDFs
Open Menu > PDF > PDF reader and choose a file. Browse pages with the navigation buttons. Save a copy preserves the full document. Edit PDF text opens the text layer and saves edited text in a new layout. Images and forms are omitted from this text export. Scans can be viewed as images. Use Photo or scan to PDF to recognize text in a photo.

Example: choose TXT to PDF, select a UTF-8 text file and choose a destination. PDF to TXT extracts selectable text from all pages. File > Save as PDF exports the active tab.

## PDF tools
Open Menu > PDF > PDF tools. To merge files, select the first document and use Add PDF for each additional document. Splitting creates a ZIP with one PDF per page. To select or reorder pages, enter 3,1-2 to place page 3 before pages 1 and 2. Removing or rotating affects the specified pages. Save page as PNG exports one page as an image. Compression optimizes internal storage and the resulting file size depends on the document. Document information shows the page count and available metadata.

## PDF shortcuts
Menu > PDF > Recently opened lists up to 15 documents. In the reader, Go to page jumps to a page number. Search advances to the next matching page and wraps around. Scans require a text layer for searching. Page actions lets you share the visible page, rotate it clockwise or edit and reflow its text. Rotation and editing save a new document. After saving, choose Open, Open folder or Share. Some cloud providers do not expose the parent folder.

## Zoom, thumbnails and document scanning
Pinch to zoom and drag to pan. Double-tap to fit the page. The reader remembers your page when you reopen the document. Tap Thumbnails to jump to a page, or tick several pages and share them together. Previous and Next browse the overview.

Menu > PDF > Photo or scan to PDF lets you capture or import photos, crop them and save a searchable PDF. OCR recognizes Latin script, including English and Dutch. Check the result using Search or PDF to TXT. Google Play services may need to download the scanner on first use.

## OCR, markup, signatures and bookmarks
In the PDF reader, open Page actions. Recognize text (OCR) processes pages without extractable text and saves a searchable copy. Highlight and add notes lets you drag over a sentence or type a note and tap to place it. With Fill and sign, place a name, date or check mark, or draw your signature directly on the page. Add several items, undo the last one and save a new PDF. A drawn signature is a visual mark, not a certificate-based digital signature. Bookmarks stores named page references on your device for this document.

## Protected releases and updates
Open a standalone Python tab and choose Menu > Build APK. For websites choose Website to app > Build APK. Check the package name, signing key status and next version code. Protected release packages Python bytecode or uses an R8-obfuscated WebView app. The website URL and required assets remain accessible. Reuse the same saved website project or Python file for updates. The signing key belongs to this Python Studio installation. Keep the installation and its data to keep signing updates.

## Text and data
Open Menu → Text and data. Search for hash, cmd or APK. Search results show Offline or Online. Online tools open JavaInUse inside the app and can send selected files to that website.

## Bash to .cmd — offline
Bash to .cmd (offline) opens a new Windows batch tab. Try echo "Hello S24". Choose Save to keep the .cmd file. A comment with a Bash line number identifies a command that needs manual translation.

## Regex search and replace — offline
Regex in this tab (offline) searches the active tab. Enter ERROR and tap Next. Use Go to line to jump to a match. Preview replacement shows the changes before you choose Apply. Cancel also stops a running search.

## Cron planner — offline
Cron planner (offline) shows the next three scheduled times in local time. Select Mon through Fri, 08 and 30. Copy 30 8 * * 1,2,3,4,5 into your scheduler. The app calculates the times without scheduling a task.

## APK overview and comparison — offline on Android
APK overview and comparison (offline, Android) shows the version, signature, permissions and size. Open your previous APK and choose Compare second APK to see what changed in the new version.

## Encoding, measuring and unpacking — offline
Other examples: decode &#x20; into a space, calculate a file’s SHA-256 or decompress a .gz file. Choose New tab for text or Save as for a file. For large files the progress dialog shows MB processed and a Cancel button.

## Removing items from My APKs
Open Menu → My APKs and tap an APK. Choose Delete APK file… to remove that particular file after confirmation. Choose Uninstall app… to ask Android to remove the installed app. The APK file remains available for reinstallation.

## HTML workspace
Open Menu → HTML workspace → Project files. The sample includes index.html, stijl.css and app.js. Edit the source in a tab, save, then open Read / preview to render the page inside Python Studio. Review HTML checks for missing local files, page titles and image descriptions, and duplicate IDs.
Import an individual file or a ZIP of your site to preserve its folder structure. Use New project file to create pages such as pages/contact.html. Open in browser starts the local server and opens the page. Browse project folder shows the files. The address works on this device while Python Studio and the server are running. Choose Stop web server to stop it.

## Adding, updating and removing extensions
Open Info → Extensions → Extension library. Select an extension to read its description, then choose Add or Update. Return to Extensions, select the installed name and run it. Removing an extension deletes its installed copy. Your original file stays in its folder.

On Windows the Extensies folder is next to the portable app. On your Galaxy, use Choose extension folder to select Documents → PythonStudio → Extensies. You can also import an individual file with Add extension (.py). An extension defines a function named def run(app). Choose Example extension → Save example for a working template. Only run Python extensions from sources you trust.

## Extensions for code and projects
Herstelpunten saves document versions and shows differences before you restore one. Eigen_codefragmenten stores reusable code and inserts it at the cursor. AI_wijzigingen lets you accept individual changes from an AI proposal.

Testpaneel runs unittest against saved project files. Select a failed test to jump to its source line. Foutuitleg explains a selected or pasted Python traceback. Python_importoverzicht navigates to imports. Taakzoeker finds TODO, FIXME and BUG markers in the active file.

## Data and Markdown extensions
CSV_controle checks the number of columns in each row. Choose comma, semicolon or tab and select an issue to open its row. JSON_controle checks JSON syntax. JSON_verkenner explores keys and lists and copies a value’s path as a JSON Pointer. Markdown_koppen navigates to headings marked with # and skips fenced code blocks.

## Android root status and GitHub
Open Android_rootstatus under Info → Extensions. On Android it shows the app UID. If su is visible, the root access check can ask your root manager for permission. This check does not root the device.

Use the GitHub search field or select Magisk, KernelSU or root documentation to open repository results in your browser. Search also works on Windows and requires no root access. Android_koppelpunten lists the filesystems visible to the Android app and their mount modes. A read/write mount can still have additional access restrictions.

## Checking configuration and invisible characters
Open Info → Extensions → Extension library and add Configuratiecontrole or Witruimtecontrole. Run the installed extension. Configuratiecontrole reads the current editor text. Choose TOML for files such as pyproject.toml or INI for files with sections such as [studio]. When the parser reports a line number, select it to jump to the error.

Witruimtecontrole lists lines with mixed tabs and spaces in the indentation, trailing whitespace, non-breaking spaces or invisible formatting characters. Select a line number to inspect it in the editor. The check leaves the document intact.

## Switching between open files
In the editor, choose File → Open tabs. Type part of a filename or path to filter the list as you type. Open PDFs appear here too. Select Unsaved changes only to list files with an asterisk. Tap a result to switch to that tab.

## Ads and cookies in a website app
Open Website to app → Settings. The ad, tracker and pop-up ad network filters block requests to known domains. The pop-up network filter is enabled by default. In the generated app you can inspect blocked domains and allow a domain for the current site.

Third-party cookies are blocked by default. Enable Block all cookies to block the site's own cookies as well. This can affect sign-in and shopping carts. Cookie banners can still appear. Rebuild the website APK to include the selected settings.

## Finding text in a generated website app
In the website app, open Menu → Zoeken op pagina (Find on page). Enter a word to highlight matches on the current page. Use ‹ and › to move between matches and × to close the search bar. The counter shows the current match and total. After navigating back, choose Menu → Vooruit (Forward) to return to the next page in your history. Rebuild existing website APKs to include these controls.

## Saving or sharing a web page
In a generated website app, choose Menu → Bladwijzer toevoegen (Add bookmark). Menu → Bladwijzers (Bookmarks) lists saved titles and addresses. Select one to open or remove it. Bookmarks remain available on the device when you reopen the app. Choose Menu → Link delen (Share link) to share the current HTTPS address using an app of your choice. Rebuild existing website APKs to include these options.

## Text size and long web pages
In the generated website app, choose Menu → Leesopties (Reading options) → Tekstgrootte (Text size). Your choice applies to all tabs in that app and is remembered after closing it. Select Systeemstandaard to restore the default. The other reading options take you to the top or bottom of a long page.

## Reviewing changes before saving
Choose File → Review changes to compare the active tab with its last saved or loaded text. For a file started from scratch, the review shows added lines. A minus marks an old line and a plus marks a new line. Each number refers to the corresponding version. Use Previous change and Next change to browse, or Go to line in editor to resume editing.

## Reopening a closed file
Choose File → Reopen closed file or press Ctrl+Shift+T in the editor. The last closed editor file opens at its previous cursor position. Repeat for up to twenty files from this session. The editor reads the saved version. Edits discarded when closing stay discarded. This feature applies to editor files with a storage location.

## Line bookmarks in the editor
Place the cursor on a line and choose Edit → Line bookmarks → Bookmark this line. Select its line number in the same list to return to it later. To remove it, place the cursor there and choose Remove bookmark from this line. Each open tab has its own bookmarks. Session recovery restores them with the tab. When the text has moved, the editor looks for the nearest line with the same content.

## Twenty text actions
Select text and choose Edit → Text actions. With no selection the action applies to the entire document. Choose a group and an action, review the result and tap Apply. Undo reverts the entire operation in one step.

Letter case: uppercase, lowercase, swap case and title case.
Arrange lines: sort ascending or descending, reverse line order, remove duplicate lines and number lines.
Whitespace: remove blank lines, collapse blank lines, trim trailing whitespace, remove all or common indentation, expand tabs to spaces and convert indentation to tabs.
Convert text: join lines, put each word on its own line, quote as a JSON string and decode a JSON string.

## Cursor and selection on a touch screen
Place the cursor and open Edit → Cursor and selection. Choose Move cursor to jump between words, lines, paragraphs or document boundaries. Choose Select text to select the current word, paragraph or text up to a boundary. Blank lines separate paragraphs. Indented block selects adjacent nonblank lines indented at least as far as the current line. Copy or edit the resulting selection, or choose Edit → Go back to previous position to return.

## Quick APK build from a Python tab
Open the Python file and choose Menu → Make APK → Quick build APK. The app name is prefilled. Python Studio checks the code and builds a single tab immediately if there are no warnings. Warnings or a selected project folder still open the build review. On Android, quick build uses the current project key, an appropriate version code and a protected release without an extra project ZIP. Use the regular project check to change signing or release options. After building, you can choose whether to install the APK.
