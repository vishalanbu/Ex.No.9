# EXPERIMENT 09
# EXPLORATION OF PROMPTING TECHNIQUES FOR IMAGE AND VIDEO GENERATION

**NAME:** Vishal.R  
**REGISTER NUMBER:** 212225040493  
**DEPARTMENT:** B.E. Computer Science and Engineering  
**COLLEGE:** Saveetha Engineering College, Thandalam  

---

## 1. AIM

To explore and understand different prompting techniques used for generating images and videos through AI models. The experiment focuses on comparing simple and detailed prompts and understanding how prompt structure affects the quality, coherence, creativity, and visual style of generated images and videos.

## 2. INTRODUCTION

Artificial Intelligence is widely used to generate images and videos from text descriptions. These technologies allow users to create visual content without requiring advanced drawing or video-editing skills.

A prompt is a text instruction given to an AI model. The AI understands the description and generates an image or video based on the information provided.

Prompt engineering is the process of writing clear and effective prompts to obtain better results.

Different prompting techniques can produce different results. A simple prompt may generate a general image or video, while a detailed prompt can provide better control over objects, colours, lighting, movements, camera angles, and visual styles.

Examples of AI tools include:

- ChatGPT Image Generation
- DALL·E
- Midjourney
- Stable Diffusion
- Sora
- Runway

## 3. PROBLEM DESCRIPTION

AI image and video generation tools sometimes produce results that do not match the user's expectations.

A simple prompt may not provide enough information about the subject, background, lighting, camera movement, or visual style.

In video generation, unclear prompts may also cause unwanted movements, inconsistent objects, and sudden scene changes.

To solve these problems, different prompting techniques must be explored and compared.

This experiment demonstrates how simple, detailed, structured, and refined prompts can improve the quality of AI-generated images and videos.

## 4. OBJECTIVES

1. To understand AI-based image and video generation.
2. To learn different prompting techniques.
3. To create simple and detailed image prompts.
4. To create simple and detailed video prompts.
5. To understand the importance of colours, lighting, and composition.
6. To explore camera angles and movements in video prompts.
7. To compare the results of different prompts.
8. To improve the quality and consistency of generated content.
9. To understand the advantages and limitations of AI generation tools.

## 5. TOOLS AND TECHNOLOGIES

| Tool / Technology | Purpose |
|---|---|
| Python | Creating a prompt-building application |
| ChatGPT Image Generation | Generating images from prompts |
| DALL·E | AI image generation |
| Stable Diffusion | AI image generation |
| Sora | AI video generation |
| Runway | AI video generation |
| Text Editor | Writing and saving prompts |
| Web Browser | Accessing AI tools |

**Note:** The Python program in this experiment prepares and saves prompts. Actual image and video generation is performed using a selected AI generation tool.

## 6. WORKING PRINCIPLE

The experiment follows a step-by-step process.

1. **Select a topic:** Choose a subject for image and video generation.
2. **Write a simple prompt:** Describe the main subject using a short sentence.
3. **Create a detailed prompt:** Add colours, background, lighting, textures, and style.
4. **Add video instructions:** Describe subject movements, camera angles, and scene changes.
5. **Generate content:** Enter the prompts into an AI image or video generation tool.
6. **Compare the outputs:** Observe the differences between simple and detailed prompts.
7. **Refine the prompt:** Add or change details to improve the result.
8. **Save the output:** Save the generated images, videos, and prompts for documentation.

### Workflow

Topic Selection → Simple Prompt → Detailed Prompt → AI Image/Video Generation → Output Comparison → Prompt Refinement → Final Output

## 7. PROMPT ENGINEERING TECHNIQUES

Different prompting techniques can be used to improve the generated results.

### Technique 1: Simple Prompting

A simple prompt contains only basic information about the required image or video.

**Image Prompt:**

"Create an image of a lion standing on a mountain."

**Expected Output:**

An image showing a lion standing on a mountain.

**Video Prompt:**

"Create a video of a lion walking on a mountain."

**Expected Output:**

A short video showing a lion walking on a mountain.

**Observation:** Simple prompts are easy to write, but they provide limited control over the final result.

### Technique 2: Detailed Prompting

A detailed prompt explains the subject, environment, colours, lighting, and style.

**Image Prompt:**

"Create a realistic image of a powerful lion standing on a rocky mountain. The lion has golden-brown fur and a thick mane. Show a beautiful natural landscape in the background with cloudy skies, detailed rocks, and cinematic lighting. Use realistic textures and sharp details."

**Expected Output:**

A realistic lion image with detailed fur, rocks, background, and lighting.

**Video Prompt:**

"Create a realistic cinematic video of a powerful golden-brown lion slowly walking across a rocky mountain. Its mane moves gently in the wind. Show distant mountains and cloudy skies in the background. Use smooth natural movement, realistic lighting, and a slow camera tracking shot."

**Expected Output:**

A cinematic video showing a lion walking naturally across a mountain.

**Observation:** Detailed prompts provide better control over the appearance and environment of the generated content.

### Technique 3: Role-Based Prompting

In this technique, the AI is given a specific role to guide its output.

**Image Prompt:**

"Act as a professional wildlife photographer. Create a realistic wildlife photograph of a lion standing on a rocky mountain. Focus on the lion's facial details, natural fur texture, and realistic outdoor lighting."

**Video Prompt:**

"Act as a professional wildlife filmmaker. Create a cinematic wildlife video of a lion walking slowly across a rocky mountain. Capture its natural movement using a smooth tracking camera shot and realistic environmental details."

**Expected Output:**

Professional-looking wildlife images and videos with natural details.

**Observation:** Role-based prompts help guide the style and presentation of the output.

### Technique 4: Structured Prompting

A structured prompt separates the instructions into different parts.

**Image Prompt:**

- Subject: A lion.
- Location: Rocky mountain.
- Background: Distant mountain ranges.
- Lighting: Natural daylight.
- Colours: Golden brown and grey.
- Style: Realistic photography.
- Quality: High detail.

**Video Prompt:**

- Subject: A lion walking.
- Location: Rocky mountain.
- Action: Slowly walking forward.
- Camera: Smooth tracking shot.
- Background: Distant mountains.
- Lighting: Natural daylight.
- Style: Cinematic wildlife video.
- Motion: Smooth and realistic.

**Expected Output:**

An image and video that follow the listed instructions.

**Observation:** Structured prompts make instructions easier to understand and organize.

### Technique 5: Iterative Prompting

Iterative prompting means improving the prompt step by step based on the generated result.

**First Image Prompt:**

"Create an image of a lion."

**Improved Image Prompt:**

"Create a realistic image of a golden-brown lion standing on a rocky mountain."

**Final Image Prompt:**

"Create a highly realistic wildlife photograph of a powerful golden-brown lion standing on a rocky mountain. Show detailed fur, a thick mane, natural daylight, distant mountains, and a cinematic composition."

**First Video Prompt:**

"Create a video of a lion walking."

**Improved Video Prompt:**

"Create a video of a lion slowly walking on a rocky mountain."

**Final Video Prompt:**

"Create a realistic cinematic video of a golden-brown lion slowly walking across a rocky mountain. Show its mane moving naturally in the wind. Use a smooth side-tracking camera movement, consistent lighting, and a stable mountain background. Maintain natural body movement throughout the video."

**Expected Output:**

The final output should contain more specific visual details and clearer movement instructions.

**Observation:** Iterative prompting helps improve the output by correcting missing or incorrect details.

## 8. PYTHON IMPLEMENTATION

The following Python program helps users prepare simple and detailed prompts for image and video generation.

It collects the subject, background, colours, lighting, and style. It then creates a prompt based on the selected generation type and saves it into a text file.

**File:** `image_video_prompt.py`

```python
def create_prompt(kind, subject, background,
                  colours, lighting, style):

    if kind == "image":
        prompt = (
            f"Create a realistic image of {subject}. "
            f"The background should contain {background}. "
            f"Use {colours} as the main colours. "
            f"Apply {lighting}. "
            f"Use a {style} visual style with clear details "
            "and balanced composition."
        )

    else:
        prompt = (
            f"Create a video showing {subject}. "
            f"The background should contain {background}. "
            f"Use {colours} as the main colours. "
            f"Apply {lighting}. "
            f"Use a {style} visual style with smooth movement, "
            "consistent scenes, and natural motion."
        )

    return prompt


def main():
    print("AI IMAGE AND VIDEO PROMPT BUILDER")
    print("---------------------------------")

    kind = input("Choose image or video: ").strip().lower()

    if kind not in ["image", "video"]:
        print("Invalid choice. Enter image or video.")
        return

    subject = input("Enter the main subject: ").strip()
    background = input("Enter the background: ").strip()
    colours = input("Enter the main colours: ").strip()
    lighting = input("Enter the lighting: ").strip()
    style = input("Enter the visual style: ").strip()

    if not all([subject, background, colours,
                lighting
```
17. RESULT

The experiment was successfully designed to explore different prompting techniques for AI-based image and video generation.

Simple, detailed, role-based, structured, and iterative prompting techniques were studied. Their effects on image quality, video movement, visual style, and scene consistency were understood.

The Python-based prompt builder was developed to create and save prompts for both image and video generation. By comparing simple and detailed prompts, we understood that clear and specific instructions can help produce better AI-generated outputs.
