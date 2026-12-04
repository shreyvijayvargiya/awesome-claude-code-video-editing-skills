# Building an AI Video Director and Editing Skills Library

Most AI video tools fail the same way. You type "make it cinematic" or "make it engaging" and get something you can't steer, can't fix and can't reuse.

I think the fix isn't a better adjective. It's better craft, written down as instructions an agent can actually follow.

So I'm building an **AI Video Director and Editing Skills Library** out of what the open-source community has already worked out. Here's the plan, the structure and the one design decision I care about most.

## Editors don't work from adjectives

A good editor never thinks "engaging". They think in decisions:

- Where does this cut land, and on what beat?
- Is this a hold, a push-in or a match cut?
- Does the audio lead the picture (J-cut) or trail it (L-cut)?
- Which B-roll covers this line without repeating the last shot?
- When does the music duck under the voice, and for how long?

If a skill can't answer questions like these, it's a vibe, not a skill. Every prompt in the library has to contain concrete instructions: how to choose shots, when to cut, how to use motion, how to pace a scene, how to sync sound.

## 50 repos, five groups

The open-source side of AI video has quietly filled up with agent skills. I'm working through 50 repositories in five groups:

- **Direction and storytelling (12):** OpenMontage, director-skills, screenwriting-skills, video-shotcraft and more.
- **Editing and post-production (13):** claude-shorts, cut-video, SeeCut, ghost-editor, oh-my-cassette and more.
- **Motion graphics (12):** the Remotion skills, HeyGen's hyperframes, bang-motion, codex-storyboard and more.
- **SaaS and product video (8):** promo-creator-skills, remotion-ads, 30x-video, product-launch-video-skill and more.
- **Explainers and styles (5):** manim_skill, anidoodle, Paper-Cut, ClaudeAnimationBase and more.

The rule is simple: **extract the craft, not the framework code.** I read the real files (SKILL.md, prompt templates, presets, schemas), keep what's reusable, and label anything I add myself as my own enhancement. If I can't find a skill in a source, it doesn't get credited to that source. Licenses get recorded per repo, because "it's on GitHub" is not a license.

## Nine skill areas

Everything gets sorted into nine independent areas, so a skill can be used on its own:

1. **Creative direction:** concept, audience, hooks, narrative structure, pacing, scene planning.
2. **Cinematography:** shot selection, angles, camera movement, lens language, framing, lighting, continuity.
3. **Storyboarding:** script to storyboard, scene decomposition, shot-by-shot planning, image-to-video planning.
4. **Editing:** jump cuts, match cuts, J and L cuts, montage, rhythm, B-roll, transitions, retention editing.
5. **Motion graphics:** kinetic typography, lower thirds, infographics, UI animation, logo animation.
6. **Animation:** whiteboard, paper-cut, stickman, collage, diagram and screen-recording animation.
7. **Audio:** voiceover direction, music, sound effects, beat sync, ducking, dialogue cleanup, mixing.
8. **Post-production:** color, captions, typography consistency, stabilization, export, final QA.
9. **Marketing video:** SaaS demos, launches, reels, founder-led, UGC-style and faceless formats.

Each one gets its own `SKILL.md` with a purpose, required inputs, decision rules, a step-by-step workflow, constraints, an output format, a quality checklist and a worked example.

## One director, not thirty prompts

On top of the nine areas sits a single orchestrator, **the Director**. It works in order:

1. Understand the input and the goal.
2. Identify the audience and platform.
3. Pick the video format.
4. Develop the concept and creative direction.
5. Write or improve the script.
6. Build the storyboard.
7. Generate the shot list.
8. Assign camera and composition.
9. Plan motion graphics and animation.
10. Assign voiceover and sound design.
11. Build the editing timeline.
12. Check continuity and pacing.
13. Run final quality checks.

The important part: **the Director picks only the specialist skills a video needs.** A 20-second SaaS feature announcement doesn't need the documentary-editing skill. Calling everything every time is how you get bloated, generic output.

## The design decision that matters: separate the layers

The renderer I have in mind is HonoJS, JavaScript and FFmpeg. But I don't want the skills tied to it, or to Remotion, or to anything else. Frameworks change. Craft doesn't.

So the output is a **framework-independent JSON timeline**, and four things are kept apart:

1. **Creative decisions** made by the AI director.
2. **Asset-generation instructions** for images, voice and clips.
3. **Timeline and editing instructions:** cuts, motion, audio, captions.
4. **Rendering-specific implementation**, the only layer that knows about FFmpeg.

Swap the renderer and the first three layers survive untouched. This is the illustrative shape I'm starting from, and I expect the repos to change it:

```json
{
  "project": {},
  "creative_direction": {},
  "scenes": [
    {
      "id": "scene_01",
      "duration": 5,
      "narration": {},
      "visual": {},
      "camera": {},
      "animation": [],
      "captions": [],
      "audio": [],
      "transitions": []
    }
  ],
  "render": {}
}
```

## Ground rules

- Practical production knowledge beats repo count. Overlaps get deduplicated; useful specialist techniques stay.
- Verified source material and my own improvements are labelled separately.
- Local-first and open-source wherever possible. Paid APIs are optional, never required.
- No blind copying of whole repositories, and attribution follows each license.

## What I expect to be missing

The last deliverable is an honest list of gaps. I expect weak coverage in areas like dialogue cleanup, real sound design, and colour grading, since most repos lean visual. If you know repos that cover them well, send them my way.

If you're building video agents, I'd love to hear which craft decision your agent still gets wrong.

## Repositories on the reading list

All 50, grouped the way I'm working through them.

### 1. Ad strategy, hooks and copy

- [marketingskills](https://github.com/coreyhaines31/marketingskills) 🆕
- [advertising-skills](https://github.com/realkimbarrett/advertising-skills) 🆕
- [rampstackco/claude-skills](https://github.com/rampstackco/claude-skills) 🆕
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) 🆕
- [keeran.ai](https://github.com/kjagsadvisors/keeran.ai) 🆕

### 2. Direction and storytelling

- [OpenMontage](https://github.com/calesthio/OpenMontage)
- [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)
- [vox-director](https://github.com/Alisa0808/vox-director)
- [video-director](https://github.com/SallyRS/video-director)
- [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)
- [director-skills](https://github.com/0xhughs/director-skills)
- [visual-skills](https://github.com/smixs/visual-skills)
- [ai-film-pipeline](https://github.com/Gregory-Esman/ai-film-pipeline)
- [vox-ai-motion-graphics-generator](https://github.com/Anil-matcha/vox-ai-motion-graphics-generator)
- [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills)
- [reelbench-skills](https://github.com/eternityspring/reelbench-skills)
- [ai-video-storyboard-skill](https://github.com/aicontentskills/ai-video-storyboard-skill)

### 3. Brand kit and templates

- [launch-video-kit](https://github.com/timscheuerai/launch-video-kit) 🆕
- [openmotion](https://github.com/nexu-io/openmotion) 🆕
- [motionboard](https://github.com/krisyangdev/motionboard) 🆕
- [opus-5-5-video-templates](https://github.com/lumian2015/opus-5-5-video-templates) 🆕

### 4. AI images, 3D and product shots

- [banana-claude](https://github.com/AgriciDaniel/banana-claude) 🆕
- [nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill) 🆕
- [cinematic-3d-video](https://github.com/cumalibilgic/cinematic-3d-video) 🆕
- [claude-animation-skill (Blender)](https://github.com/DisturbedMediaGroup/claude-animation-skill) 🆕
- [app-3d-video-skill](https://github.com/huypham85/app-3d-video-skill) 🆕
- [creator-generalist](https://github.com/codepawl/creator-generalist) 🆕

### 5. AI video generation

- [inference-sh-skills/skills](https://github.com/inference-sh-skills/skills)
- [ai-agents-skills](https://github.com/hoodini/ai-agents-skills)
- [generative-media-skills](https://github.com/calesthio/generative-media-skills)
- [mcp-flow-google](https://github.com/molkex/mcp-flow-google) 🆕
- [flow-mcp](https://github.com/GTAI-1/flow-mcp) 🆕

### 6. UGC, avatars and talking heads

- [hypit](https://github.com/hypit-ai/hypit) 🆕
- [video-factory](https://github.com/LordVayron/video-factory) 🆕
- [ghostfeed-ai/skills](https://github.com/ghostfeed-ai/skills) 🆕
- [static-to-video-ad](https://github.com/holy-templar/static-to-video-ad) 🆕
- [heygen-com/skills](https://github.com/heygen-com/skills)
- [lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video)
- [avatar-mix](https://github.com/Upload-Post/avatar-mix)
- [lipnardo](https://github.com/AgriciDaniel/lipnardo)
- [talking-avatar-video-skill](https://github.com/beatra-ai/talking-avatar-video-skill)
- [avatar-skills](https://github.com/puntorigen/avatar-skills)

### 7. Screen capture and UI demos

- [agent-screenplay](https://github.com/gmpetrov/agent-screenplay) 🆕
- [cursorcam](https://github.com/Avijit07x/cursorcam) 🆕
- [skill-video-studio](https://github.com/aaitor/skill-video-studio) 🆕
- [tabretake](https://github.com/gnawbit/tabretake) 🆕
- [demo-studio](https://github.com/AlexAnsart/demo-studio) 🆕
- [demo-video-skill](https://github.com/surajshetty3416/demo-video-skill) 🆕
- [agentcut](https://github.com/AmirS2411/agentcut) 🆕
- [flow-video-recorder](https://github.com/muayadjamal/flow-video-recorder) 🆕
- [appshot](https://github.com/trunghaiy/appshot) 🆕

### 8. Motion graphics and animation

- [remotion-dev/skills](https://github.com/remotion-dev/skills)
- [hyperframes](https://github.com/heygen-com/hyperframes)
- [motion-skills](https://github.com/iart-ai/motion-skills)
- [motion-design-skills](https://github.com/iart-ai/motion-design-skills)
- [animate](https://github.com/cth9191/animate)
- [remotion-motion-graphics-skill](https://github.com/Liamrjohnston/remotion-motion-graphics-skill)
- [bang-motion](https://github.com/bangtutorial/bang-motion)
- [motion-video-skill](https://github.com/bestagentkits/motion-video-skill)
- [remotion-video-skill](https://github.com/wshuyi/remotion-video-skill)
- [hyperframes-motion-director](https://github.com/geekjourneyx/hyperframes-motion-director)
- [motion-video-kit](https://github.com/echris6/motion-video-kit)
- [claude-remotion-kickstart](https://github.com/jhartquist/claude-remotion-kickstart)

### 9. Stock footage, B-roll and assets

- [claude-video (stock-footage promos)](https://github.com/AgriciDaniel/claude-video) 🆕
- [1ai-skills (b-roll-finder)](https://github.com/oyi77/1ai-skills) 🆕
- [agent-video-editor (CC0 sounds and graphics)](https://github.com/kmilo93sd/agent-video-editor) 🆕
- [troykelly/claude-skills (pexels-media)](https://github.com/troykelly/claude-skills) 🆕

### 10. Editing and post-production

- [ai-video-editing-skills](https://github.com/AskEditor/ai-video-editing-skills)
- [FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline)
- [claude-youtube-editor](https://github.com/hassancs91/claude-youtube-editor)
- [claude-shorts](https://github.com/AgriciDaniel/claude-shorts)
- [cut-video](https://github.com/louisedesadeleer/cut-video)
- [video-use](https://github.com/browser-use/video-use)
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
- [ghost-editor](https://github.com/kurbaitaev/ghost-editor)
- [video-editing-skill](https://github.com/kajisho5/video-editing-skill)
- [oh-my-cassette](https://github.com/Cassette-Editor/oh-my-cassette)
- [claude-ffmpeg-skill](https://github.com/ychoi-kr/claude-ffmpeg-skill)
- [claude-code-video-toolkit](https://github.com/digitalsamba/claude-code-video-toolkit)
- [claude-faceless-shorts-creator](https://github.com/hassancs91/claude-faceless-shorts-creator)

### 11. Voiceover, captions and dubbing

- [elevenlabs/skills](https://github.com/elevenlabs/skills)
- [claude-voice-over-to-video-skill](https://github.com/drewharvey/claude-voice-over-to-video-skill)
- [transcription-skill](https://github.com/kajisho5/transcription-skill)
- [subtitle-skill](https://github.com/kajisho5/subtitle-skill)
- [synchronicity-labs/skills](https://github.com/synchronicity-labs/skills) 🆕
- [clueso-ai/skills](https://github.com/clueso-ai/skills) 🆕
- [perso-dubbing-plugin](https://github.com/perso-ai/perso-dubbing-plugin) 🆕
- [eachlabs/skills](https://github.com/eachlabs/skills) 🆕

### 12. Music and sound design

- [soundkit](https://github.com/soundza/soundkit) 🆕
- [motion-graphics-skills (original soundtracks)](https://github.com/Mort1d/motion-graphics-skills) 🆕
- [audio-production-skill](https://github.com/kajisho5/audio-production-skill)

### 13. Color, thumbnails and analysis

- [thumbnail-skill](https://github.com/kajisho5/thumbnail-skill)
- [color-grading-skill](https://github.com/kajisho5/color-grading-skill)
- [media-analysis-skill](https://github.com/kajisho5/media-analysis-skill)

### 14. Variants, export and QA

- [ad-video-skills](https://github.com/iart-ai/ad-video-skills) 🆕
- [shaderera](https://github.com/shaderera/shaderera) 🆕
- [product-demo-director](https://github.com/crimeacs/product-demo-director) 🆕
- [motlab](https://github.com/staryone/motlab) 🆕

### 15. Publishing and performance

- [upload-post-skill](https://github.com/Upload-Post/upload-post-skill) 🆕
- [claude-code-social-media-skill](https://github.com/guyaga/claude-code-social-media-skill) 🆕
- [publora/skills](https://github.com/publora/skills) 🆕
- [socialclaw](https://github.com/ndesv21/socialclaw) 🆕
- [postiz-content-skills](https://github.com/gitroomhq/postiz-content-skills)
- [youtube-marketing-skills](https://github.com/adityaarsharma/youtube-marketing-skills)

### 16. SaaS and product video

- [agentic-product-demo](https://github.com/Alexwtlf/agentic-product-demo)
- [remotion-marketing-video-skill](https://github.com/xsourabhsharma/remotion-marketing-video-skill)
- [saas-motion-kit](https://github.com/tugrawork-creator/saas-motion-kit)
- [remotion-ad-video-skill](https://github.com/leosssvip-dot/remotion-ad-video-skill)
- [30x-video](https://github.com/norahe0304-art/30x-video)
- [remotion-ads](https://github.com/Maartenlouis/remotion-ads)
- [product-launch-video-skill](https://github.com/memex-lab/product-launch-video-skill)
- [claude-code-plugins (promo-video)](https://github.com/buildatscale-tv/claude-code-plugins)

### 17. Explainers and creative styles

- [anidoodle](https://github.com/alexgreensh/anidoodle)
- [manim_skill](https://github.com/adithya-s-k/manim_skill)
- [video-explainer](https://github.com/petergyang/video-explainer)
- [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase)
- [explainer-video-skills](https://github.com/iart-ai/explainer-video-skills)

### 18. Shorts and social

- [stickman-video-director](https://github.com/kaomei/stickman-video-director)
- [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)
- [lumreels](https://github.com/lumtekvn/lumreels)
- [Motion-graphics-skill](https://github.com/mattypark/Motion-graphics-skill)
- [heditor](https://github.com/pycodebr/heditor)
- [paper-reel](https://github.com/haiderfarooq3/paper-reel)
- [papercut-explainer](https://github.com/0xS4N4TG/papercut-explainer)
- [purffle-shorts](https://github.com/Chamanrajragu/purffle-shorts)
- [Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill)

### 19. Music videos

- [PDoomVideo](https://github.com/JohnHeibel/PDoomVideo)
- [vocaloid-style-mv-pipeline](https://github.com/EGSECDA/vocaloid-style-mv-pipeline)
- [claude-mv-skill](https://github.com/Joker-chichi/claude-mv-skill)
- [claude-music-video](https://github.com/TheMarco/claude-music-video)
- [claude-music-videos](https://github.com/IdkwhatImD0ing/claude-music-videos)
- [functional-emotions-video](https://github.com/ledbetterljoshua/functional-emotions-video)

### 20. Curated lists (for finding more)

- [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)
- [Claude-Code-Video-Toolkit](https://github.com/wilwaldon/Claude-Code-Video-Toolkit)
- [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills)

---

More to come in future; do follow and visit our website.

Cheers,
Shrey
