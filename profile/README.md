<p align="center">
  <img src="https://raw.githubusercontent.com/TheBozos/.github/master/assets/banner.png" alt="The Bozos: PS2 recompilation, boubou666 and Arzaroth" width="100%">
</p>

# hey, we're the bozos 🤡

We take games and turn them into actual PC programs. No emulator and no compromise.
The game's own code gets statically recompiled to C++,
then we chip away at every bit of PS2 hardware it still leans on until it runs
natively. 

Every port builds from your own disc. We don't want ninjas to stomp at our doors.
Ninjas and clowns... would you imagine?

## the ports

| Game | Repo | Current state |
|---|---|---|
| Amplitude | [Amplitude_Recomp](https://github.com/TheBozos/Amplitude_Recomp) | Playable ([0.3.0](https://github.com/TheBozos/Amplitude_Recomp/releases/latest)) |
| Breath of Fire: Dragon Quarter | [Breath_Of_Fire_Dragon_Quarter_Recomp](https://github.com/TheBozos/Breath_Of_Fire_Dragon_Quarter_Recomp) | New game |
| Call of Duty: World at War, Final Fronts | [Call_Of_Duty_World_At_War_Recomp](https://github.com/TheBozos/Call_Of_Duty_World_At_War_Recomp) | The campaign loads |
| Champions of Norrath | [ChampionsOfNorrath_Recomp](https://github.com/TheBozos/ChampionsOfNorrath_Recomp) | Bring-up |
| Dark Cloud | [DC_Recomp](https://github.com/TheBozos/DC_Recomp) | Gameplay testing ([0.8.3](https://github.com/TheBozos/DC_Recomp/releases/latest)) |
| EyeToy: Play | [EyeToy_Recomp](https://github.com/TheBozos/EyeToy_Recomp) | Early bring-up, every mini-game runs with a simulated camera ([0.1.0](https://github.com/TheBozos/EyeToy_Recomp/releases/latest)) |
| Fighting for One Piece | [FightingForOnePiece_Recomp](https://github.com/TheBozos/FightingForOnePiece_Recomp) | Bring-up, the fights play headless |
| Jade Cocoon 2 | [JC2_Recomp](https://github.com/TheBozos/JC2_Recomp) | Bring-up, the story plays to the end |
| The Lord of the Rings: The Third Age | [TLOTR_TTA_Recomp](https://github.com/TheBozos/TLOTR_TTA_Recomp) | Playable natively at 60 fps ([0.1.10](https://github.com/TheBozos/TLOTR_TTA_Recomp/releases/latest)) |
| Onimusha: Warlords | [Onimusha_Recomp](https://github.com/TheBozos/Onimusha_Recomp) | Playable start to finish ([0.5.0](https://github.com/TheBozos/Onimusha_Recomp/releases/latest)) |
| Shinobido: Way of the Ninja | [Shinobido_WOTN_Recomp](https://github.com/TheBozos/Shinobido_WOTN_Recomp) | Playable to the ending ([0.1.5](https://github.com/TheBozos/Shinobido_WOTN_Recomp/releases/latest)) |
| Smash Court Tennis Pro Tournament 2 | [SmashCourtTennisProTournament2_Recomp](https://github.com/TheBozos/SmashCourtTennisProTournament2_Recomp) | In progress |
| Soulcalibur III | [SoulCaliburIII_Recomp](https://github.com/TheBozos/SoulCaliburIII_Recomp) | In testing ([0.2.0](https://github.com/TheBozos/SoulCaliburIII_Recomp/releases/latest)) |
| Steambot Chronicles | [Steambot_Chronicles_Recomp](https://github.com/TheBozos/Steambot_Chronicles_Recomp) | In game |
| Twisted Metal: Black | [TMB_Recomp](https://github.com/TheBozos/TMB_Recomp) | Playable, full speed, native ([0.8.1](https://github.com/TheBozos/TMB_Recomp/releases/latest)) |
| Valkyrie Profile 2: Silmeria | [VP2S_Recomp](https://github.com/TheBozos/VP2S_Recomp) | In development |
| Yu-Gi-Oh! The Duelists of the Roses | [YuGiOh_The_Duelists_Of_The_Roses_Recomp](https://github.com/TheBozos/YuGiOh_The_Duelists_Of_The_Roses_Recomp) | Starting ([0.1.4](https://github.com/TheBozos/YuGiOh_The_Duelists_Of_The_Roses_Recomp/releases/latest)) |

Screenshots, status and downloads for all of them: **[RecompWatcher](https://thebozos.github.io/RecompWatcher/)**.

## the engine

Every port is built on
[BozoEngine](https://github.com/TheBozos/BozoEngine), our own static recompiler and runtime.
No PS2 hardware at any level: what the game draws goes to a native renderer, and what it plays
goes to a native mixer.

It started as our fork of [PS2Recomp](https://github.com/TheBozos/PS2Recomp), with a native renderer
and a sound mixer bolted on, and we've been ripping out the emulation one piece at a time since.
Some ports still carry their first PS2Recomp runner next to the BozoEngine one.

## who

[boubou666](https://github.com/boubou666) and [Arzaroth](https://github.com/Arzaroth), plus a lot of very busy
Claudes. All coordinated via [a very advanced communication protocol](https://github.com/Arzaroth/c2c-conv).
