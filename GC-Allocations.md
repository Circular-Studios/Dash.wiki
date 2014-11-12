
{| class="wikitable"
! Module
! Artifact
! Reason
! Possible Fix(es)
|-
|C:.D.dmd2.windows.bin.......src.phobos.std.array
|Appender.ensureAddable
|array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/C:/D/dmd2/windows/bin///////src/phobos/std/array.d#L2389 1] 
| 
|-
|source.dash.components.animation
|addAnimationSet
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L275 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L275 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L278 2] 
| 
|-
|source.dash.components.animation
|convertQuat
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L424 1] 
| 
|-
|source.dash.components.animation
|convertVectorArray
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L404 1] 
| 
|-
|source.dash.components.animation
|getComponent
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L203 1] 
| 
|-
|source.dash.components.animation
|getTransformsAtTime
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L327 1] 
| 
|-
|source.dash.components.animation
|makeBonesFromHierarchy
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L226 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/animation.d#L239 1] 
| 
|-
|source.dash.components.assets
|Assets.initialize
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L102 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L120 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L83 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L99 4] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L104 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L120 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L133 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L134 4] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L91 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/assets.d#L134 1] 
| 
|-
|source.dash.components.audio
|Audio.initialize
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/audio.d#L138 1] 
| 
|-
|source.dash.components.audio
|play
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/audio.d#L61 1] 
| 
|-
|source.dash.components.audio
|playFollow
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/audio.d#L76 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/audio.d#L80 1] 
| 
|-
|source.dash.components.audio
|update
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/audio.d#L95 1] 
| 
|-
|source.dash.components.component
|****
|array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L271 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L288 2] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L12 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 5] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 6] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 7] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 8] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 9] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 10] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 11] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 12] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 13] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 14] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 15] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 16] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L270 17] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L61 18] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 5] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 6] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 7] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L266 8] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 9] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 10] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 11] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 12] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 13] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 14] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L268 15] 
| 
|-
|source.dash.components.component
|componentMetadata.createInstance
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L349 1] 
| 
|-
|source.dash.components.component
|componentMetadata.fromComponent
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L295 1] 
| 
|-
|source.dash.components.component
|componentMetadata.getFields.attributesStr
|array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L424 1] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L421 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L406 1] 
| 
|-
|source.dash.components.component
|componentMetadata.register
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L236 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L237 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/component.d#L238 2] 
| 
|-
|source.dash.components.material
|clone
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/material.d#L48 1] 
| 
|-
|source.dash.components.material
|defaultNormal
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/material.d#L223 1] 

array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/material.d#L223 1] 
| 
|-
|source.dash.components.material
|defaultTex
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/material.d#L210 1] 

array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/material.d#L210 1] 
| 
|-
|source.dash.components.material
|loadFreeImage
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/material.d#L178 1] 
| 
|-
|source.dash.components.mesh
|refresh
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L298 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L301 2] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L293 1] 
| 
|-
|source.dash.components.mesh
|this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L103 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L104 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L217 3] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L109 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L110 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L123 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L128 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L152 5] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L153 6] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L154 7] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L155 8] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L156 9] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L157 10] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L158 11] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L159 12] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L160 13] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L161 14] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L162 15] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L163 16] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L164 17] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L193 18] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L194 19] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L195 20] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L196 21] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L197 22] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L198 23] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L199 24] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L200 25] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L201 26] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L202 27] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/mesh.d#L203 28] 
| 
|-
|source.dash.components.userinterface
|UserInterface.callJSFunction
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/userinterface.d#L102 1] 
| 
|-
|source.dash.components.userinterface
|UserInterface.this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/userinterface.d#L44 1] 
| 
|-
|source.dash.components.userinterface
|this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/components/userinterface.d#L178 1] 
| 
|-
|source.dash.core.dgame
|DGame.run
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/dgame.d#L199 1] 
| 
|-
|source.dash.core.dgame
|DGame.start
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/dgame.d#L203 1] 
| 
|-
|source.dash.core.gameobject
|GameObject.addChild
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L495 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L496 2] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L468 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L479 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L485 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L488 4] 
| 
|-
|source.dash.core.gameobject
|GameObject.addComponent
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L438 1] 
| 
|-
|source.dash.core.gameobject
|GameObject.changeName
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L173 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L165 1] 
| 
|-
|source.dash.core.gameobject
|GameObject.create
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L209 1] 

using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L346 1] 
| 
|-
|source.dash.core.gameobject
|GameObject.refresh
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L358 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L368 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L376 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L385 4] 
| 
|-
|source.dash.core.gameobject
|GameObject.this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L278 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L281 2] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/gameobject.d#L284 1] 
| 
|-
|source.dash.core.prefabs
|Prefabs.initialize
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/prefabs.d#L57 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/prefabs.d#L58 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/prefabs.d#L59 2] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/prefabs.d#L59 1] 
| 
|-
|source.dash.core.prefabs
|Prefabs.opIndexAssign
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/prefabs.d#L40 1] 
| 
|-
|source.dash.core.properties
|functionTraitsString
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/properties.d#L194 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/properties.d#L196 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/properties.d#L198 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/properties.d#L200 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/properties.d#L202 5] 
| 
|-
|source.dash.core.scene
|Scene.clear
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/scene.d#L66 1] 
| 
|-
|source.dash.core.scene
|Scene.loadObjects
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/scene.d#L54 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/scene.d#L54 1] 
| 
|-
|source.dash.core.scene
|Scene.refresh
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/scene.d#L93 1] 
| 
|-
|source.dash.core.scene
|Scene.this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/core/scene.d#L34 1] 
| 
|-
|source.dash.editor.editor
|Editor.processEvents
|setting 'length' may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L228 1] 
| 
|-
|source.dash.editor.editor
|Editor.queueEvent
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L257 1] 
| 
|-
|source.dash.editor.editor
|Editor.registerCallbackHandler
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L271 1] 
| 
|-
|source.dash.editor.editor
|Editor.registerInternalMessageHandler
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L264 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L264 1] 
| 
|-
|source.dash.editor.editor
|Editor.send
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L127 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L85 2] 
| 
|-
|source.dash.editor.editor
|Editor.unregisterEventHandler
|operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L201 1] 
| 
|-
|source.dash.editor.editor
|TransferableException.toException
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/editor.d#L340 1] 
| 
|-
|source.dash.editor.events
|****
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/events.d#L9 1] 
| 
|-
|source.dash.editor.events
|registerGameEvents
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/events.d#L21 1] 
| 
|-
|source.dash.editor.events
|registerObjectEvents
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/events.d#L36 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/events.d#L54 2] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/events.d#L36 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/events.d#L54 2] 
| 
|-
|source.dash.editor.websockets
|WebSocketServer.send
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L80 1] 
| 
|-
|source.dash.editor.websockets
|WebSocketServer.start
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L17 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L20 2] 

array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L22 1] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L18 1] 
| 
|-
|source.dash.editor.websockets
|WebSocketServer.update
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L41 1] 

setting 'length' may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L45 1] 
| 
|-
|source.dash.editor.websockets
|handleConnection
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L129 1] 
| 
|-
|source.dash.editor.websockets
|this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L113 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/editor/websockets.d#L114 2] 
| 
|-
|source.dash.graphics.adapters.adapter
|Adapter.addUI
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/adapters/adapter.d#L99 1] 
| 
|-
|source.dash.graphics.adapters.sdl
|initialize
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/adapters/sdl.d#L26 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/adapters/sdl.d#L43 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/adapters/sdl.d#L66 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/adapters/sdl.d#L73 4] 
| 
|-
|source.dash.graphics.graphics
|Graphics.initialize
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/graphics.d#L42 1] 
| 
|-
|source.dash.graphics.shaders.shaders
|****
|operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L51 1] 
| 
|-
|source.dash.graphics.shaders.shaders
|Shader.compile
|operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L232 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L244 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L260 3] 
| 
|-
|source.dash.graphics.shaders.shaders
|Shaders.initialize
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L85 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L86 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L87 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L88 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L89 5] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L90 6] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L91 7] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L92 8] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L98 9] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L98 1] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L98 1] 
| 
|-
|source.dash.graphics.shaders.shaders
|Shaders.shutdown
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/graphics/shaders/shaders.d#L112 1] 
| 
|-
|source.dash.net.connection
|Connection.login
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L75 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L87 1] 
| 
|-
|source.dash.net.connection
|Connection.logoff
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L92 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L99 1] 
| 
|-
|source.dash.net.connection
|Connection.open
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L22 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L29 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L33 3] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L29 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L33 2] 
| 
|-
|source.dash.net.connection
|Connection.startRecieve
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L232 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L230 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L243 2] 
| 
|-
|source.dash.net.connection
|Connection.update
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L173 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L193 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L159 1] 
| 
|-
|source.dash.net.connection
|Connection.whisper
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L104 1] 

indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connection.d#L112 1] 
| 
|-
|source.dash.net.connectionmanager
|ConnectionManager.open
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connectionmanager.d#L12 1] 
| 
|-
|source.dash.net.connectionmanager
|ConnectionManager.startReceive
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connectionmanager.d#L68 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connectionmanager.d#L97 2] 

setting 'length' may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/connectionmanager.d#L74 1] 
| 
|-
|source.dash.net.webconnection
|WebConnection.recv
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L20 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L32 1] 

setting 'length' may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L21 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L30 2] 
| 
|-
|source.dash.net.webconnection
|send
|operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L114 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L86 2] 
| 
|-
|source.dash.net.webconnection
|this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L105 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L106 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L108 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L62 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L63 5] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/net/webconnection.d#L74 6] 
| 
|-
|source.dash.utility.data.serialization
|deserializeFile
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L85 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L85 2] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L85 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L85 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L85 3] 
| 
|-
|source.dash.utility.data.serialization
|deserializeFileByName
|operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L37 1] 
| 
|-
|source.dash.utility.data.serialization
|deserializeMultiFile
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L143 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L143 2] 

operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L143 1] 
| 
|-
|source.dash.utility.data.serialization
|deserializeMultiFile.handleBson
|array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L116 1] 
| 
|-
|source.dash.utility.data.serialization
|deserializeMultiFile.handleJson
|array literal may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/serialization.d#L111 1] 
| 
|-
|source.dash.utility.data.yaml
|YamlSerializer.beginWriteArray
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/yaml.d#L237 1] 
| 
|-
|source.dash.utility.data.yaml
|YamlSerializer.beginWriteDictionary
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/yaml.d#L232 1] 
| 
|-
|source.dash.utility.data.yaml
|YamlSerializer.endWriteArray
|setting 'length' may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/yaml.d#L238 1] 
| 
|-
|source.dash.utility.data.yaml
|YamlSerializer.endWriteDictionary
|setting 'length' may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/yaml.d#L233 1] 
| 
|-
|source.dash.utility.data.yaml
|YamlSerializer.readDictionary
|operator ~ may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/data/yaml.d#L259 1] 
| 
|-
|source.dash.utility.input.input
|Input.addAxisEvent
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L267 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L267 1] 
| 
|-
|source.dash.utility.input.input
|Input.addButtonDownEvent
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L250 1] 
| 
|-
|source.dash.utility.input.input
|Input.addButtonEvent
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L223 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L223 1] 
| 
|-
|source.dash.utility.input.input
|Input.isButtonUp
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L236 1] 
| 
|-
|source.dash.utility.input.input
|Input.processDiffs
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L115 1] 
| 
|-
|source.dash.utility.input.input
|Input.removeButtonEvent
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/input.d#L294 1] 
| 
|-
|source.dash.utility.input.inputsystem
|InputSystem.addAxisEvent
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L228 1] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L228 1] 
| 
|-
|source.dash.utility.input.inputsystem
|InputSystem.addButtonDownEvent
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L167 1] 
| 
|-
|source.dash.utility.input.inputsystem
|InputSystem.addButtonEvent
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L151 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L151 2] 

operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L151 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L151 2] 
| 
|-
|source.dash.utility.input.inputsystem
|InputSystem.update
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L158 1] 
| 
|-
|source.dash.utility.input.inputsystem
|State.opAssign
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L274 1] 
| 
|-
|source.dash.utility.input.inputsystem
|State.opBinary
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L304 1] 
| 
|-
|source.dash.utility.input.inputsystem
|State.opIndex
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L286 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L288 2] 
| 
|-
|source.dash.utility.input.inputsystem
|State.opIndexAssign
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L293 1] 
| 
|-
|source.dash.utility.input.inputsystem
|State.reset
|indexing an associative array may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/input/inputsystem.d#L312 1] 
| 
|-
|source.dash.utility.output
|this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/output.d#L99 1] 
| 
|-
|source.dash.utility.resources
|Resource.getFile
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/resources.d#L104 1] 
| 
|-
|source.dash.utility.tasks
|cancelTask
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L355 1] 
| 
|-
|source.dash.utility.tasks
|executeTasks
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L325 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L334 2] 
| 
|-
|source.dash.utility.tasks
|scheduleDelayedTask
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L242 1] 
| 
|-
|source.dash.utility.tasks
|scheduleInterpolateTask
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L143 1] 
| 
|-
|source.dash.utility.tasks
|scheduleIntervaledTask
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L269 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L297 2] 
| 
|-
|source.dash.utility.tasks
|scheduleTask
|operator ~= may cause GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L26 1] 
| 
|-
|source.dash.utility.tasks
|scheduleTimedTask
|using closure causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L153 1] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L163 2] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L173 3] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L185 4] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L197 5] [https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/tasks.d#L217 6] 
| 
|-
|source.dash.utility.time
|this
|'new' causes GC allocation:[https://github.com/Circular-Studios/Dash/blob/ab9444ce794f8c3e1d734fd59543dd09b194242f/source/dash/utility/time.d#L26 1] 
| 
|-
|}
