# vfx_notes
Notes on various shells, shell commands, programs, and resources used in VFX production.

## Table of Contents
- [Shell](#shell)
  - [Common Tools](#common-tools)
  - [Bash](#bash)
  - [Tcsh](#tcsh)
- [Nuke](#nuke)
  - [Python (Nuke)](#python-nuke)
  - [Tcl (Nuke)](#tcl-nuke)
- [Python](#python)
  - [Shotgun](#shotgun)
- [Formulas](#formulas)
  - [Focal Length](#focal-length)
  - [Canon EXIF data](#canon-exif-data)
  - [Fractional F-Stops](#fractional-f-stops)
  - [ND Optical Density to Stops](#nd-optical-density-to-stops)
  - [TMI to RGB Gain](#tmi-to-rgb-gain)
  - [Kelvin Color Temperature to RGB](#kelvin-color-temperature)
- [Resources](#resources)
  - [Color](#color)
  - [Delivery](#delivery)
  - [IT](#it)
  - [Lighting and Lookdev](#lighting-and-lookdev)
  - [Math](#math)
  - [Open Source](#open-source)
  - [Optics and Cameras](#optics-and-cameras)
  - [Pipeline](#pipeline)
  - [Python (Resources)](#python-resources)
  - [Software](#software)
  - [Virtualization](#virtualization)

<a id="shell"></a>
## Shell
<a id="common-tools"></a>
### Common Tools
#### cat
Read and print a file to the shell.

Print the contents of file.txt:
```commandline
cat file.txt
```

For more info:
```commandline
man cat
```


#### chmod
Used to change file permissions. Useful for limiting or sharing access to files.

**Quick safety note:** prefer least-privilege permissions first, then relax only if needed.

Set file to execute/read/write access to user only:
```commandline
chmod 700 /path/to/file
```

Set file to read/write for user and group (safer team-share default):
```commandline
chmod 660 /path/to/file
```

Set file to read/write for everyone (rare; potentially risky):
```commandline
chmod 666 /path/to/file
```

When to use / when not to use:
- Use `660` when files are shared inside a trusted group and other users should have no access.
- Avoid `666` for scripts, configs, or production assets; world-writable files can be modified by any local user.

To change all the directories to 755 (drwxr-xr-x):
```commandline
find /path/to/file -type d -exec chmod 755 {} \;
```

To change all the files to 644 (-rw-r--r--):
```commandline
find /path/to/file -type f -exec chmod 644 {} \;
```

For more info:
```commandline
man chmod
```


#### cp
Copy a file to a new location or a new name.

Make a copy of an existing file in the same directory:
```commandline
cp /path/to/file.txt /path/to/newfile.txt
```

Copy a file to a different directory:
```commandline
cp /path/to/file.txt /new/path/to/newfile.txt
```

Copy an entire directory and it's contents to a different directory:
```commandline
cp -r /path/to/dir /path/to/newdir
```

For more info:
```commandline
man cp
```


#### ffmpeg
ffmpeg is a video and audio encoder commonly used in vfx

A number of useful examples of generating videos for a vfx pipeline are available here:
https://trac.ffmpeg.org/wiki/Encode/VFX


#### find
Search for files or directories in a filesystem.

Find a file named "demo_reel.mov":
```
find /path/to/search/ -name "demo_reel.mov"
```

Find a file with a .mov extension modified in last 2 days:
```
find /path/to/search/ -mtime -2 -name "*.mov"
```

Load every QT found into a single RV session:
```
find /path/to/search/ -mtime -2 -name "*.mov" -exec rv {} +
```

For more info:
```
man find
```


#### grep
File pattern search tool.

**Quick compatibility note:** `grep -r` works widely, but `rg` (ripgrep) is usually faster for large trees and respects ignore files.

Find every line in a file that contains the text "file" in it:
```commandline
grep 'file' /path/to/file.nk
```

Find every line in every log file in a directory that contains the text "render" in it:
```commandline
grep -r --include='*.log' 'render' /path/to/files/
```

Find the path to every file that contains the text "compositing":
```commandline
grep -rl --include='*.log' 'compositing' /path/to/files/
```

Equivalent with ripgrep (recommended for large projects):
```commandline
rg -n 'render' /path/to/files/
rg -l 'compositing' /path/to/files/
```

When to use / when not to use:
- Use recursive search on scoped paths (show/shot/task folders) to avoid accidental full-filesystem scans.
- Avoid running broad recursive searches from `/` or very large mount points unless you intentionally need that scope.

For more info:
```commandline
man grep
```


#### mv
Move files or directories.

Move file to new location:
```commandline
mv /source/path/file.txt /dest/path/file.txt
```

Move folder to new location:
```commandline
mv /source/path/dir /dest/path/dir
```

Rename a file:
```commandline
mv /source/path/file.txt /source/path/new_file.txt
```

For more info:
```commandline
man mv
```


#### rm
Delete files or directories. Be careful, there is not an "undo".

Delete file:
```
rm /path/to/file.txt
```

Delete directory and contents:
```
rm -r /path/to/dir
```

For more info:
```
man rm
```


#### rsync
Copy files from or to a local or remote system.
Transfers only the differences in files such as a new file or a change in a file. This is very useful for creating backup systems.

Sync a folder and all files and sub-directories from one location to another:
```
rsync --recursive /path/to/dir/ /path/to/backup/dir/
```

A day of work has gone by. Let's sync again but only the new or changed files:
```
rsync --recursive --ignore-existing /path/to/dir/ /path/to/backup/dir/
```

Another day has gone by. Let's run a test to see which files would be transferred:
```
rsync --recursive --ignore-existing --dry-run /path/to/dir/ /path/to/backup/dir/
```

Transfer files to a remote server:
```
rsync --recursive --ignore-existing /path/to/dir/ user@remote:/path/to/backup/dir/
```

For more info:
```
man rsync
```


#### ssh
Used for securely logging into remote machines.

Log into remote machine with user "worker":
```
ssh worker@remote
```

Use a specific identity key to log into a remote machine:
```
ssh -i ~/.ssh/remote_key.pem worker@remote
```

SSH can use a config file to set commonly used configurations.
First make the file:
```
touch ~/.ssh/config
```

To set our configuration in the file, add this to ~/.ssh/config:
```
Host remote
	HostName remote
	Port 22
	User pi
	IdentityFile ~/.ssh/remote_key.pem
```

Now we can login to the remote server with a shorter command:
```
ssh remote
```


#### tar
Used to put data into archive files for security or file transfer.

To compress:
```
tar -zcvf archive_name.tar.gz folder_to_compress
```

To extract:
```
tar -zxvf archive_name.tar.gz
```


<a id="bash"></a>
### Bash
#### Environment Variables
Setting a basic environment variable:
```
export TEST_VAR="/some/path"
```

Running a command to set a variable.
In this case, the current directory:
```
export CURDIR=$(pwd)
```


#### Aliases
```
alias ls_all='ls -l'
```


<a id="tcsh"></a>
### Tcsh
#### Environment Variables
```
setenv TEST_VAR "/some/path"
```

#### Aliases
```
alias ls_all 'ls -l'
```


<a id="nuke"></a>
## Nuke
<a id="python-nuke"></a>
### Python

These examples target Python 3 in modern Nuke versions. Run them in Nuke's Script Editor or a Nuke Python session. For standalone scripts that run inside Nuke, import the module first.

```python
import nuke
```

Example of iterating through selected nodes in the current group:

```python
for node in nuke.selectedNodes():
    print(node.name())
```

Filter selected nodes by class:

```python
for node in nuke.selectedNodes("Camera2"):
    print(node.name())
```

Get the current script path (an unsaved script may return a default name):

```python
print(nuke.root().name())
```

Get the class of a selected node. Check that the selection is not empty before accessing it:

```python
if nuke.selectedNodes():
    print(nuke.selectedNode().Class())
```

Find Read nodes in the current group:

```python
for node in nuke.allNodes("Read"):
    print(node.name())
```

To include Read nodes inside nested groups from the root, use recursive traversal:

```python
for node in nuke.allNodes("Read", group=nuke.root(), recurseGroups=True):
    print(node.fullName())
```

Look up an existing node by name and make it the only selected node in its group. Looking it up alone does not select it:

```python
node = nuke.toNode("Noise1")
if node is not None:
    node.selectOnly()
```

Run a Tcl command from Python. This example assumes a node named Blur1 exists in the current context:

```python
print(nuke.tcl("value", "Blur1.size"))
```

Set defaults for newly created nodes in init.py (GUI and terminal sessions) or menu.py (GUI only). See the [Foundry guide to setting default values](https://learn.foundry.com/nuke/content/comp_environment/configuring_nuke/setting_default_parameter_values.html).

```python
nuke.knobDefault("Blur.size", "20")
```

File-format-specific defaults use class.format.knob; consult the available options in your Nuke version before setting an enumeration default.

Read the expression from channel 0 of an animatable numeric knob (for example, the size knob on Blur1). The animation curve contains the expression; toScript() instead produces the knob's serialized Nuke script representation.

```python
node = nuke.toNode("Blur1")
if node is not None:
    knob = node["size"]
    if knob.hasExpression(0):
        curve = knob.animation(0)
        if curve is not None:
            print(curve.expression())
```

List knob names on all selected nodes. selectedNodes() returns a list; knobs() belongs to an individual node:

```python
for node in nuke.selectedNodes():
    for knob_name in node.knobs():
        print(node.name(), knob_name)
```

Set the postage stamp value on all immediate Read children of selected Group nodes. This edits the script; use an undo group so the operation can be reverted together.

```python
nuke.Undo.begin("Enable Read postage stamps")
try:
    for group in nuke.selectedNodes("Group"):
        for node in group.nodes():
            if node.Class() == "Read":
                node["postage_stamp"].setValue(True)
finally:
    nuke.Undo.end()
```

Use the [Nuke Python API Reference](https://learn.foundry.com/nuke/developers/latest/pythondevguide/) for version-specific behavior.

<a id="tcl-nuke"></a>
### Tcl
Useful expressions and tcl for Nuke

On/Off in GUI mode
```
$gui
$gui ? 1 : 0
$gui ? 1 : 16 #scanline render
```

Use python wrapped in tcl
```
[python nuke.tcl("value", "gain")]
```

Check node directly above this one and return some values for a knob:
```
[value [value input[value 0].name].distortion2] + [value [value input[value 0].name].distortion1]  > 0 ? 1:0
```

Nuke Random Range between max and min values
```
(1.1 - .9) * random(t) + .9
```

Random curve expression
```
(random(1,frame*1)*1)+0
```

or just simplified:
```
random(1,frame)
```

This creates a curve containing random values between 0 and 1. The breakdown controls:
```
(random(seed,frame*frequency)*amplitude)+valueOffset
```

Simple html for label knobs
```html
<font color="red">Some red text</font> # change font color
<font color="blue">Some blue text</font> # a different font color
<font align="left">Left aligned text
<b>Bold text</b> # bold text
```

Metadata get exr compression type
```
[metadata exr/compression]
```

Root dir
```
[file dirname [knob [topnode].file]]
```

Filename
```
[file tail [knob [topnode].file]]
```

Value of this node's first knob
```
[value this.first]
```

Value of the first input's first knob
```
[value this.input0.first]
```

Value of the second input's first knob
```
[value this.input1.first]
```

Value of top most node in chain's first knob
```
[value [topnode].first]
```

Retime a Camera with a Timewarp node named TimeWarp1.
Useful when matchmove tracks the plate and then a retime is applied to match editorial.
Place this expression on translate, rotate, and focal knobs
```
curve(TimeWarp1.lookup)
```

Useful for determining if sharpening is needed on retimes
Example with a Timewarp node named Timewarp1
```
abs(rint(TimeWarp1.lookup)-TimeWarp1.lookup) > 0.15 ? 1:0
```

Using TCL lindex and split to get a specific portion of a file path
In this case we split on the directory separator "/" and choose index 3 (the fourth item in the resulting list). A leading slash produces an empty first element.
```
[ lindex [split [value [topnode].file] / ] 3 ]
```

Normalize (assuming valuesMax is greater than valuesMin)
```
(value - valuesMin)/(valuesMax - valuesMin)
```


<a id="python"></a>
## Python
<a id="shotgun"></a>
### Shotgun
All examples using Shotgun's demo projects

Find all project names
```python
sg.find('Project',[],['name'])
```

Find info on a specific shot
```python
shot = 'bunny_150_0200'
sg.find('Shot', [['project', 'is', {'type': 'Project', 'id': 70}], ['code', 'is', shot]], [ 'code', 'sg_status_list', 'tags', 'sg_sequence'])
```

Get all shots in a specific sequence
```python
sg.find('Shot', [['project', 'is', {'type': 'Project', 'id': 70}], ['sg_sequence', 'is', {'type': 'Sequence', 'id': 37, 'name': 'bunny_150'}]], ['code', 'sg_sequence', 'tags'])
```


<a id="formulas"></a>
## Formulas
<a id="focal-length"></a>
### Focal Length
```math
​2 * atan(hap / (2 * focal)) * 180 / pi degrees( ​2 * atan(hap / (2 * focal)))
```

<a id="canon-exif-data"></a>
### Canon EXIF data
Shutter
```
1 / (2^value)
```

```
1 / (2^"6.32193") = 0.0125
```

Aperture
```
sqrt(2^value)
```

```
sqrt(2^8) = 16
```


<a id="fractional-f-stops"></a>
### Fractional F-Stops

Calculate a new aperture f-number from a starting f-number and an offset in exposure stops. In the formulas below, ^ denotes exponentiation, not Python's XOR operator.

```text
new_fstop = sqrt(2^(log2(fstop^2) + fraction))

# Equivalent simplified form:
new_fstop = fstop * 2^(fraction / 2)
```

- **fstop**: Starting f-number (positive, dimensionless).
- **fraction**: Signed stop offset. Positive values stop down (higher f-number, less light); negative values open up (lower f-number, more light), assuming camera exposure settings and lens transmission are otherwise unchanged.

Examples:

- f/4 and +1/3 stop: f/4.490 (approximately f/4.5).
- f/4 and +1 stop: f/5.657 (conventional displayed f/5.6).
- f/4 and -1 stop: f/2.828 (approximately f/2.8).

The results are ideal f-numbers; cameras often display rounded values. See [Canon's definition of f-number](https://support.usa.canon.com/kb/index?id=ART157200&page=content).

<a id="nd-optical-density-to-stops"></a>
### ND Optical Density to Stops

Convert neutral density filter optical density (OD) to the number of exposure stops lost.

```text
stops = log(10^density) / log(2)

# Equivalent simplified form:
stops = density * log2(10)
transmission = 10^(-density)
```

- **density**: Optical density (non-negative, dimensionless).
- **stops**: Positive light reduction in stops.
- **transmission**: Fraction of incident light transmitted (multiply by 100 for percent).

Use the same base for both logarithms in the first equation.

| Optical density | Stops lost (approx.) | Transmission (approx.) |
| --- | ---: | ---: |
| 0.3 | 1.00 | 50.12% |
| 0.6 | 1.99 | 25.12% |
| 0.9 | 2.99 | 12.59% |
| 1.2 | 3.99 | 6.31% |

To estimate the exposure compensation for a filter, add the corresponding number of exposure stops using aperture, shutter time or sensitivity as appropriate. See [Edmund Optics' neutral density filter reference](https://www.edmundoptics.com/knowledge-center/application-notes/optics/understanding-neutral-density-filters/).

<a id="tmi-to-rgb-gain"></a>
### Temperature / Magenta / Intensity (TMI) to RGB Gain

A simple channel-gain recipe for artistic color and intensity adjustments. The controls are dimensionless offsets, with zero as the neutral setting and gain 1.0 as no change. The three controls below are defined independently.

**Temperature (T)**

```text
R_gain = 1 - T / 2
G_gain = 1
B_gain = 1 + T / 2
```

Positive T increases blue and reduces red (a cooler bias). For T = 0.4, the RGB gains are (0.8, 1.0, 1.2).

**Magenta / Green (M)**

```text
R_gain = 1 + M / 3
G_gain = 1 - M * 2 / 3
B_gain = 1 + M / 3
```

Positive M increases red and blue relative to green. For M = 0.3, the RGB gains are (1.1, 0.8, 1.1).

**Intensity (I)**

```text
R_gain = G_gain = B_gain = 1 + I
```

For I = 0.25, the RGB gains are (1.25, 1.25, 1.25).

Apply the selected gain to each linear RGB channel by multiplication. This is a creative control recipe, not a physical color-temperature (Kelvin) conversion, a chromatic adaptation transform or a guarantee of constant luminance. The look depends on the working RGB space. Extreme offsets can produce negative gains; choose appropriate control ranges rather than assuming these equations clamp values. The intensity control is a linear gain offset, not an exposure-stop offset.


<a id="kelvin-color-temperature"></a>
### Kelvin Color Temperature to RGB

Convert a blackbody color temperature to an approximate light color in a specified RGB color space. The polynomial fit is valid for 1667–25000 K. It estimates the CIE 1931 Planckian locus; actual daylight, fluorescent and LED illuminants may have a different chromaticity or spectral distribution at the same correlated color temperature (CCT).

**1. Kelvin to CIE xy**

Using the [Kang et al. (2002) approximation](https://colour.readthedocs.io/en/master/_modules/colour/temperature/kang2002.html), with T in Kelvin and u = 1000 / T:

```text
1667 <= T <= 4000:
    x = -0.2661239*u^3 - 0.2343589*u^2 + 0.8776956*u + 0.179910

4000 < T <= 25000:
    x = -3.0258469*u^3 + 2.1070379*u^2 + 0.2226347*u + 0.24039

1667 <= T <= 2222:
    y = -1.1063814*x^3 - 1.34811020*x^2 + 2.18555832*x - 0.20219683

2222 < T <= 4000:
    y = -0.9549476*x^3 - 1.37418593*x^2 + 2.09137015*x - 0.16748867

4000 < T <= 25000:
    y = 3.0817580*x^3 - 5.8733867*x^2 + 3.75112997*x - 0.37001483
```

Here ^ denotes exponentiation. Do not extrapolate the fit outside its stated range. The xy values describe chromaticity, not intensity or a separate green/magenta tint.

**2. CIE xy to XYZ and linear RGB**

Normalize luminance Y to 1 for a relative light color:

```text
X = x / y
Y = 1
Z = (1 - x - y) / y

RGB_linear = M * [X, Y, Z]^T
```

Choose the XYZ-to-RGB matrix M for the working space. These matrices use column vectors and are rounded to six decimal places:

```text
Linear sRGB / Rec.709 primaries (D65):
M = [[ 3.240970, -1.537383, -0.498611],
     [-0.969244,  1.875968,  0.041555],
     [ 0.055630, -0.203977,  1.056972]]

ACEScg / AP1 primaries (ACES white):
M = [[ 1.641023, -0.324803, -0.236425],
     [-0.663663,  1.615332,  0.016756],
     [ 0.011722, -0.008284,  0.988395]]
```

Matrix references: [W3C linear sRGB conversion](https://www.w3.org/TR/css-color-4/) and [ACEScg specification](https://docs.acescentral.com/encodings/acescg/) (AP1 primaries and ACES white point used to derive the second matrix). No chromatic adaptation is applied in this step: the goal is to represent the illuminant's color, not neutralize it.

| Kelvin | CIE x | CIE y | Linear sRGB (Y = 1) | ACEScg (Y = 1) |
| ---: | ---: | ---: | --- | --- |
| 3200 | 0.423182 | 0.399078 | (1.677, 0.867, 0.326) | (1.310, 0.919, 0.444) |
| 6500 | 0.313494 | 0.323663 | (1.043, 0.984, 1.035) | (1.000, 0.991, 1.111) |
| 10000 | 0.280698 | 0.288306 | (0.873, 0.994, 1.430) | (0.919, 0.994, 1.481) |

A 6500 K blackbody is not exactly D65. The ACES white point is also distinct from a 6000 K blackbody. Keep unclipped floating-point RGB values for scene-linear work; some illuminants are outside the chosen RGB gamut.

**3. Optional display swatch**

For a simple illustrative sRGB swatch only, normalize the linear sRGB triplet by its largest channel, clamp to [0, 1], then apply the sRGB transfer function per channel c:

```text
c <= 0.0031308:  encoded = 12.92*c
c >  0.0031308:  encoded = 1.055*c^(1/2.4) - 0.055
```

For example, 3200 K gives approximately (1.000, 0.746, 0.478) in encoded sRGB. This normalization and clipping are for display illustration, not for applying to scene-linear imagery.

**4. White balance (source to target)**

The RGB triplets above describe light color, not correction gains. To neutralize an estimated source white or adapt it to another white, use a chromatic adaptation matrix, such as Bradford. Convert source and destination chromaticities to W_src and W_dst in XYZ, both with Y = 1.

```text
B = [[ 0.8951,  0.2664, -0.1614],
     [-0.7502,  1.7135,  0.0367],
     [ 0.0389, -0.0685,  1.0296]]

ratio = (B * W_dst) / (B * W_src)  # component-wise division
C_XYZ = inverse(B) * diag(ratio) * B
C_RGB = M * C_XYZ * inverse(M)
RGB_corrected = C_RGB * RGB_linear
```

Here diag builds a diagonal matrix from the ratio vector; all other products are matrix or matrix-vector multiplication. For an ACEScg white-balance example, adapting a 3200 K source white to the ACES reference white (x = 0.32168, y = 0.33767) maps approximately (1.310, 0.919, 0.444) to (1, 1, 1). Identical source and destination whites produce the identity transform. This operates on linear RGB, not log or display-encoded values. For camera-specific white balance, use the camera's calibration and known ingest/color-management transforms; a Kelvin estimate alone cannot reconstruct the actual illuminant or camera response. See [Colour's chromatic adaptation reference](https://colour.readthedocs.io/en/latest/generated/colour.adaptation.matrix_chromatic_adaptation_VonKries.html).

<a id="resources"></a>
## Resources
<a id="color"></a>
### Color
https://nick-shaw.github.io/cinematiccolor/cinematic-color.html#
http://brucelindbloom.com/
https://opencolorio.org/
https://github.com/AcademySoftwareFoundation/OpenColorIO
https://github.com/AcademySoftwareFoundation/OpenColorIO-Config-ACES
https://github.com/AcademySoftwareFoundation/openexr-images
https://www.colour-science.org/
https://github.com/colour-science
https://github.com/colour-science/OpenColorIO-Configs
http://mikeboers.com/blog/2013/11/07/linear-raw-conversions
https://nick-shaw.github.io/cinematiccolor/full-and-legal-ranges.html
https://chrisbrejon.com/cg-cinematography/
https://acescentral.com/
https://www.babelcolor.com/colorchecker.htm

<a id="delivery"></a>
### Delivery
https://opencontent.netflix.com/

<a id="it"></a>
### IT
https://docs.ansible.com/ansible/latest/

<a id="lighting-and-lookdev"></a>
### Lighting and Lookdev
https://lollypopman.com/lighting-club/
https://academy.substance3d.com/courses/the-pbr-guide-part-1

<a id="math"></a>
### Math
https://en.wikipedia.org/wiki/Spherical_coordinate_system
https://en.wikipedia.org/wiki/Rotation_matrix
https://en.wikipedia.org/wiki/Euclidean_distance
https://en.wikipedia.org/wiki/Feature_scaling
https://en.wikipedia.org/wiki/Quaternion
https://en.wikipedia.org/wiki/Transformation_matrix
https://en.wikipedia.org/wiki/Sawtooth_wave
https://ocw.mit.edu/courses/mathematics/18-06-linear-algebra-spring-2010/video-lectures/

<a id="open-source"></a>
### Open Source
https://github.com/FFmpeg/FFmpeg
https://github.com/OpenImageIO/oiio
https://github.com/AcademySoftwareFoundation
https://github.com/AcademySoftwareFoundation/openvdb
https://github.com/AcademySoftwareFoundation/openexr
https://github.com/NatronGitHub/Natron
https://github.com/alembic/alembic
https://www.blender.org/

<a id="optics-and-cameras"></a>
### Optics and Cameras
https://en.wikipedia.org/wiki/Circle_of_confusion
https://jtra.cz/stuff/essays/bokeh/#what_is_bokeh
https://vfxcamdb.com/


<a id="pipeline"></a>
### Pipeline
https://github.com/pyblish/pyblish-base
https://getavalon.github.io/2.0/

<a id="python-resources"></a>
### Python
https://docs.python-guide.org/

<a id="software"></a>
### Software
http://vfxplatform.com/

<a id="virtualization"></a>
### Virtualization
https://github.com/AcademySoftwareFoundation/aswf-docker
https://docs.docker.com/develop/develop-images/dockerfile_best-practices/
https://www.codementor.io/@jquacinella/docker-and-docker-compose-for-local-development-and-small-deployments-ph4p434gb
