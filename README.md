# Month 1: Flappy-style one-tap game

The program repo for Month 1. It starts as an empty Unity project with our settings. After each class, that class's code and notes are added here and tagged with the class name (for example `W1C2`).

## Get started
1. On GitHub, click **Fork** and create the fork under your own account.
2. Clone your fork, then open the folder in **Unity Hub → Add → Add project from disk**.
3. Open it with **Unity 6000.3.29f1**, the exact version. If Hub offers to upgrade, the answer is no.

## After each class
- **Get the new code and notes:** press **Sync fork** on your fork's GitHub page, then pull.
- **Go back to any class:** every class has a tag. See *Program Git rules* for the three commands.

## Where things go
```
Assets/
  _Project/    Your work: Scenes (Main, BugHunt), Scripts, Prefabs, Sprites
  Demos/       Our class code, one folder per class. Read it; don't edit it
  Settings/    Render pipeline and input settings (leave as is)
Docs/          Recaps, the weekly assignment and readings, one folder per week
```
If Sync fork reports a conflict in one of our files, keep our version.

## What's already set up
| Setting | Value |
|---|---|
| Unity | 6000.3.29f1 (Unity 6.3 LTS), Universal 2D (URP 2D Renderer) |
| Input | **Input System Package (New)** only. The old `Input` class is not used |
| Version control | Force Text serialization, Visible Meta Files, Unity `.gitignore` |
| Android | Portrait, IL2CPP, ARM64 |
| Text | TextMesh Pro resources already imported |

## The Unity Git rules
1. Commit the `.meta` file with every asset, and never delete one by hand.
2. Keep the Unity `.gitignore`. Never commit `Library/`.
3. Move and rename assets only in Unity's Project window.
4. Everyone uses the same Unity version.
5. Commit `Assets/`, `Packages/` and `ProjectSettings/`, and nothing else.
6. Force Text and Visible Meta Files are already set. Leave them on.
7. Don't edit a shared scene at the same time as someone else. Work in prefabs and your own test scene.

The details are in *Program Git rules* (`Docs/Week1/`, after the first class).

---
*KIGI Academy · Program material for participants.*
