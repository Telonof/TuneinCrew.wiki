# Creating a Radio XML (Linux)
Because there is no easy-to-use GUI for making these radios, you will have to make a valid XML file for TuneinCrew to read.

By the end of this guide you should have an XML file that is close to this:
```xml
<project>
  <fmod>/home/user/programs/fmod/fmod_designercl.exe</fmod>
  <radio>
    <id>EXMP</id>
    <name>Example Radio</name>
    <logo>path-to-dds-file</logo>
    <jingles>
      <file>path-to-audio</file>
    </jingles>
    <songs>
      <song>
        <file>path-to-audio</file>
        <name>Example Name</name>
        <artist>One Singer</artist>
        <year>2026</year>
        <length>0:10</length>
      </song>
      <song>
        <file>path-to-audio</file>
        <name>Example Name2</name>
        <artist>One Singer</artist>
        <year>2026</year>
        <length>0:12</length>
        <force>0</force>
        <volume>0</volume>
      </song>
    </songs>
  </radio>
</project>
```

## Global Project Config
Start by making a blank XML file and adding a \<project> node. It should look like:
```xml
<project>
</project>
```

### FMOD Node
Next, between the two \<project> nodes add a \<fmod> node with a path to where the command line tool for FMOD Designer is located. An example of this would be `/home/user/programs/fmod/fmod_designercl.exe`. Make sure to do this without quotation marks.

If need be, also add another node under the fmod node called \<prefix>. This will be the prefix before the executable that will serve as the program to run first. An example of this would be `/usr/bin/wine` which would run the executable under wine.

### Radio Node
Now below \<fmod> or \<prefix> add a \<radio> node. This will house all information regarding the actual radio itself. You are also able to have multiple radio stations inside one project file by simply adding more radio nodes.

Your XML should now look like:
```xml
<project>
    <fmod>/home/user/programs/fmod/fmod_designercl.exe</fmod>
    <!-- Optional if not needed -->
    <prefix>/usr/bin/wine</prefix>
    <radio>
    </radio>
    <!-- Additional radio nodes can be added below-->
    <radio>
    </radio>
</project>
```

## Radio Config
### ID Node
Each radio must contain a 4 character long ID, not only to keep the names small for certain files in The Crew, but to serve as a unique identifier for your radio. You can use any letter or number, and they are case sensitive so `EXMP` and `ExMP` are considered different.\
 Simply add a \<id> node in between your two radio nodes.

### Name Node
This serves as the name for the radio as it appears in-game and inside PitCrew.\
Put a \<name> node under the \<id> one.

### Logo Node
> This is completely optional, you are free to skip this step if you want.

This will add a logo to appear inside the game along with your songs.

First get a 1:1 square DXT5 DDS image. It is up to you to convert your image to DXT5 DDS and crop it down to a 1:1 aspect ratio. (64x64, 128x128, 512x512 etc.)

Then, simply add the path to the file (Example: `/home/user/projects/radio/exmplogo.dds`) to a new \<logo> node under the \<name> node.

### Jingles Node
> This is completely optional, you are free to skip this step if you want.

By adding a jingles node you can add random radio advertisements/jingles that will play between songs. Because FMOD Designer is Windows only, these paths have to be based on how your wine prefix sees it. 

An example of this is if you have a file at `/home/user/music/jingle_1.mp3` and you have E: mounted to `/home/user` in your dosdrives, then you would write `E:\music\jingle_1.mp3`

Once you have all your paths for your jingles, simply add a \<jingles> node, then inside it add as many \<file> nodes as you want jingles, each one containing the path to your audio files.

### Songs Node
This simply encapsulates all the songs you'll be adding to your radio. Add a \<songs> node under the node you added last in this section.

<br></br>
Your XML should now look like:
```xml
<project>
  <fmod>/home/user/programs/fmod/fmod_designercl.exe</fmod>
  <prefix>/usr/bin/wine</prefix>
  <radio>
    <id>EXMP</id>
    <name>Example Radio</name>
    <!-- Remember logo and jingles are completely optional and do not need to be added to your XML -->
    <logo>/home/user/projects/radio/exmplogo.dds</logo>
    <jingles>
      <file>E:\music\jingle_1.mp3</file>
    </jingles>
    <songs>
    </songs>
  </radio>
</project>
```

## Song Config
For each song you add, a \<song> node is required between the \<songs> node. If you plan to have 2 you would do something like
```xml
<songs>
    <song>
        <!-- Song data 1 -->
    </song>
    <song>
        <!-- Song data 2 -->
    </song>
</songs>
```

The rest of these explanations all go inside each song node.

### File Node
This node will be a path to your song, either relative or absolute.\
This tool has only been tested with `.wav`, `.ogg`, and `.mp3`. It could work with `.flac` and `.wma` as well, but these are untested.

Add the path to your song inside a \<file> node. Once again as with jingles above. The path has to be how your wine prefix sees it since this path is only used for FMOD Designer.

If you have a file at `/home/user/music/example.mp3` for example and you have E: mounted to `/home/user` in your dosdrives, then you would write `E:\music\example.mp3`.

### Name Node
> Starting with this node, the rest of these are completely optional and can be safely skipped. Although are highly recommend to fill out unless you don't mind `UNKNOWN` appearing on the name, artist, year, or length of the song.

The name of the song as it will appear in-game. Add a \<name> node under the \<file> node.

### Artist Node
The artist of the song as it will appear in-game. Add a \<artist> node under whatever last node you added.

### Year Node
### Length Node
You get the drill. Add a \<year> or \<length> node respectively.

### Force Node
This sets when the highpass cutoff filter disappears completely.

>Not adding this node will automatically set it to gradually disappear until you hit 80km in-game, in line with the other radio stations.

Setting it to `0` for example, will make it so the filter doesn't take effect.

Setting it to `200` for example, will make it so the filter slowly becomes less pronounced as you drive until you hit 200km.

The max you can set this filter is at 300km.

Add a \<force> node along with the km number.

### Volume Node
This sets the specific volume of the track.

>Not adding this node will automatically set the volume at a 0% difference, meaning nothing will change.

Setting to -1 for example will lower the target dB by 1.

Setting to -60 for example will make it nearly impossible to hear.

Add a \<volume> node along with any number positive or negative.

<br>
Your XML should now look like:

```xml
<project>
  <fmod>/home/user/programs/fmod/fmod_designercl.exe</fmod>
  <prefix>/usr/bin/wine</prefix>
  <radio>
    <id>EXMP</id>
    <name>Example Radio</name>
    <logo>/home/user/projects/radio/exmplogo.dds</logo>
    <jingles>
      <file>E:\music\jingle_1.mp3</file>
    </jingles>
    <songs>
      <song>
        <file>E:\music\example.mp3</file>
        <!-- Remember everything below this is optional -->
        <name>Example Name</name>
        <artist>One Singer</artist>
        <year>2026</year>
        <length>0:10</length>
        <force>0</force>
        <volume>-2</volume>
      </song>
    </songs>
  </radio>
</project>
```

And that is all you need to make a radio station in The Crew. Now you can continue with the instructions in the README.