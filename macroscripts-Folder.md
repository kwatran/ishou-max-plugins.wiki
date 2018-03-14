The macroscripts folder contains the scripts that can be called at run-time. These scripts include shortcuts to allow opening and closing Kage.

## List of scripts

### checkKageOpen.mcr

This script is used to open Kage. If Kage is already open, this script will not do anything.

### toggleKage.mcr

This is the main script used to open and close Kage. You can assign this script to a shortcut key to open and close Kage.

### toggleExport.mcr

The purpose of this script is to use the Kage export function without opening Kage. This script will call the same Export material interface as Kage.

### toggleImport.mcr

The purpose of this script is to use the Kage import function without opening Kage. This script will call the same Import material interface as Kage.

### toggleClone.mcr

The purpose of this script is to use the Kage clone function without opening Kage.

## About Macroscripts

At the top of each macroscript is a description used by 3DSMax. For example:

	category:"Kage" 
	toolTip:"インポート" 
	buttonText:"Open/Close Import"
	icon:#("kagemain", 3)

This description is used to create shortcuts in 3DS Max.