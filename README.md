# MaximaTeXMaths
A maxima extension for LibreOffice, based on TeXMaths extension

## Overview
**MaximaTeXMaths** is a LibreOffice extension that brings the power of **Maxima** (computer algebra system) directly into the TexMaths equation editor. This fork of Roland Baudin's TexMaths adds seamless Maxima integration for symbolic computation within LibreOffice Writer.

## Key Features
- **Maxima Commands** : Execute Maxima commands directly from TexMaths dialog
- **LaTeX Output** : Results automatically converted to LaTeX and inserted as equations
- **Context Management** : Save/load Maxima context per document (functions, variables, assumptions)
- **Cross-platform** : Windows and Linux support
- **Interactive Context** : Define functions and variables that persist across calculations

## Installation
1. Download `MaximaTexMaths-1.0.oxt`
2. LibreOffice → **Tools** → **Extension Manager** → **Add**
3. Select the `.oxt` file and install
4. Configure Maxima path in **Tools** → **TexMaths** → **System Configuration**

## Requirements
- LibreOffice 7.0+
- Maxima 5.40+ 
- LaTeX distribution (TeX Live, MiKTeX)

## Quick Start
1. Open TexMaths dialog (**Insert** → **Math** → **TexMaths**)
2. Enter Maxima commands in the dedicated field
3. Click **Maxima Calculate** → LaTeX result appears automatically
4. Use **LaTeX** button to render as SVG/PNG image

## Example
```
Input: integrate(sin(x)^2, x)
Output: (x/2)-(sin(2*x)/4)
```

