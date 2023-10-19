# Denam0's Ultimate Guide to UI

UI can be very confusing, especially for beginners, and attempting it for yourself can be frustrating and time consuming. My goal with this guide is to hopefully explain how UI works in Terraria, and how to use it right.

## Preface

I am not at all fully knowledgeable in UI, and I may say some things that are inaccurate.

## Basics

UI consists of 3 main parts:

* The **ModSystem**:
    This is what controls "showing the UI"
* The **UIState**:
    This is essentially the "canvas" of the UI.
* The **UIElements**:
    These are individual "units," like text, or images.

A UIState is comprised of various UIElements. These elements themselves can also contain other elements. When that happens, the element which contains an element is referred to as a **parent**, and the element being contained is called the **child**.

The UIState and elements are then shown by setting the User Interface to that state inside the ModSystem.

## Initial Setup

To be done...