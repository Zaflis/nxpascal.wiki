# nxGLUI
----
uses dglOpenGL, [nxGL](nxGL), [nxGraph](nxGraph), [nxTypes](nxTypes), [nxUI](nxUI)

## Classes
  * TGLUI (TCustomUI)
  
## TGLUI
```pascal
constructor Create(texturePath: string);
```
Create OpenGL-based UI, and load textures using given texture-path.

```pascal
procedure Draw;
```
Draw whole UI.

```pascal
procedure LoadTextures(path: string);
```
Load UI textures from this path.

```pascal
procedure DrawElement(e: TUIElement);
procedure DrawSubElements(e: TUIContainer);
procedure DrawButton(e: TUIButton);
procedure DrawCheckBox(e: TUICheckBox);
procedure DrawDropDown(e: TUIDropDown);
procedure DrawEdit(e: TUIEdit);
procedure DrawImage(e: TUIImage);
procedure DrawLabel(e: TUILabel);
procedure DrawList(e: TUIList);
procedure DrawMemo(e: TUIMemo);
procedure DrawPanel(e: TUIPanel);
procedure DrawScrollBar(e: TUIScrollBar);
procedure DrawTab(e: TUITab);
procedure DrawTabControl(e: TUITabControl);
procedure DrawWindow(e: TUIWindow);
```
Draw specific UI elements.