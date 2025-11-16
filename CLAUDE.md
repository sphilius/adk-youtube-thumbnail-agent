# CLAUDE.md - Development Guide for YouTube Thumbnail Generator

**Last Updated**: November 16, 2025
**Project Status**: Production-Ready ✅
**Last Modified**: 6 months ago (stability release)

---

## Quick Start for New Developers

### Understanding the Project
This is an **AI-powered YouTube thumbnail style cloner** that:
1. Analyzes thumbnails from YouTube channels using vision AI
2. Extracts design patterns, colors, typography, and composition rules
3. Generates new original thumbnails matching those visual styles
4. Incorporates user-uploaded images into generated thumbnails

**Core Technologies**:
- Python 3 with Google ADK (Agent Development Kit)
- Google Gemini 2.5 Flash for LLM/vision
- OpenAI DALL-E for image generation
- YouTube Data API v3

### Project Structure

```
youtube_thumbnail_agent/
├── agent.py                          # ROOT: Manager orchestrator
├── constants.py                      # Configuration (models, paths, sizes)
├── shared_lib/
│   ├── callbacks.py                  # Image callback for user uploads
│   └── image_utils.py                # Image utilities
└── sub_agents/
    ├── thumbnail_scraper/            # Phase 1: YouTube scraping
    ├── thumbnail_analyzer_agent/     # Phase 2: Detailed analysis
    ├── prompt_generator/             # Phase 3: Prompt creation
    └── generate_image_agent/         # Phase 4: DALL-E generation
```

### Entry Point
**File**: `youtube_thumbnail_agent/agent.py`
**Main Agent**: `thumbnail_agent` (Gemini 2.5 Flash)
**Run Command**: `python -m youtube_thumbnail_agent.agent`

---

## Architecture Deep Dive

### The 5-Phase Workflow

```
┌─────────────────────────────────────────┐
│ Root Agent: thumbnail_agent             │
│ (Orchestrator, guides user through      │
│  5 phases)                              │
└──────────────────┬──────────────────────┘
                   │
        ┌──────────┼──────────┬───────────┬───────────────┐
        ▼          ▼          ▼           ▼               ▼
    PHASE 1    PHASE 2    PHASE 3    PHASE 4         OUTPUT
    ────────   ────────   ────────   ────────        ──────
    Scraper    Analyzer   Prompt     Generator       Thumbnail
                Guide                 Image           1536x1024
```

### Phase 1: Thumbnail Scraping
**Agent**: `thumbnail_scraper_agent` (LLmAgent)
**Tool**: `scrape_channel.py`
**What it does**:
- Takes YouTube channel URL/handle/ID from user
- Uses YouTube Data API v3 to fetch latest videos
- Filters out YouTube Shorts (≤ 300 seconds)
- Downloads first 5 thumbnail images
- Saves to `images/reference_images/` directory

**Key Logic**:
```python
- Get channel ID from URL/handle
- Fetch videos using API (filtering out Shorts)
- Download image URLs as binary PNG/JPG
- Save with sequential naming
```

### Phase 2: Thumbnail Analysis
**Agent**: `thumbnail_analyzer_agent` (SequentialAgent + LoopAgent)
**Structure**: Uses advanced ADK patterns for complex workflows

**LoopAgent Component** (Loops max 20 times):
1. **thumbnail_selector_agent**: Picks next unanalyzed thumbnail
2. **analysis_process_agent** (Sequential):
   - Selects thumbnail to analyze
   - Performs vision analysis (extract design elements)
   - Saves analysis to state
3. **Accumulates** findings in state

**Then (After loop completes)**:
4. **style_guide_generator_agent**: Creates comprehensive style guide

**Output**: Detailed style guide describing:
- Color palettes and usage patterns
- Typography (fonts, sizes, weights, colors)
- Composition and layout patterns
- Common design elements and shapes
- Text overlay patterns
- Overall visual tone/aesthetic

**Key Implementation Details**:
- Uses Gemini Vision API for thumbnail analysis
- Accumulates findings across multiple images
- Creates detailed, structured style guide
- State-based persistence across agent boundaries

### Phase 3: Prompt Generation
**Agent**: `prompt_generator` (Standard Agent)
**Tool**: Saves prompt to state (no dedicated tool)
**What it does**:
- Reads the generated style guide from state
- Asks user for video title and brief topic
- Makes autonomous design decisions
- Creates ultra-detailed image generation prompt
- Automatically detects and saves user-uploaded images via callback

**Key Features**:
- Calls `before_model_callback` which:
  - Detects inline images in user messages
  - Saves them to `images/assets/` with sequential naming
  - Tracks asset paths for next phase
- Incorporates detected assets into prompt
- No preference questions - assumes channel style is definitive

**User-Uploaded Assets**:
- Detected via `callback_context` in LLM request
- Saved as `user_asset_1.jpg`, `user_asset_2.jpg`, etc.
- Automatically used by image generation agent

### Phase 4: Image Generation
**Agent**: `generate_image_agent` (Standard Agent)
**Tool**: `create_image.py` (OpenAI DALL-E integration)
**What it does**:
- Takes detailed prompt from prompt_generator
- Accesses user assets from `images/assets/` directory
- Generates thumbnail using OpenAI `gpt-image-1` model
- Saves as artifact + local file
- Supports iterative refinement

**Smart Asset Incorporation Logic**:
```
First Generation:
├─ If assets exist → use images.edit endpoint with assets
└─ If no assets → use images.generate endpoint

Subsequent Edits (iterations):
├─ If previous thumbnail + assets → use edit with both
├─ If previous thumbnail only → use edit with thumbnail
└─ If new assets uploaded → incorporate them
```

**Output Formats**:
- Saved as artifact in Claude (if ArtifactService configured)
- Saved locally to `images/generated/youtube_thumbnail.png`
- Image size: 1536x1024 (YouTube landscape)
- Format: PNG

**User Interaction**:
- User can request refinements/changes
- Each iteration improves upon previous thumbnail
- Assets automatically incorporated into next version

---

## Key Implementation Details

### State Management Pattern
States flow between agents via `tool_context.state`:

```python
# Thumbnail paths
state["thumbnail_path"] = str  # Path to generated thumbnail
state["thumbnail_generated"] = bool  # Generation status

# Analysis data
state["analyzed_thumbnails"] = list  # List of analyzed images
state["style_guide"] = str  # Comprehensive style guide

# Prompt and generation
state["generated_prompt"] = str  # Image generation prompt
state["image_filename"] = str  # Generated filename
state["image_version"] = str  # Artifact version
```

### Image Asset Upload Workflow
**Mechanism**: `before_model_callback` in `shared_lib/callbacks.py`

```python
def before_model_callback(callback_context, llm_request):
    # Extracts inline image parts from user message
    # Saves to images/assets/ with sequential naming
    # Returns None to continue normal flow
```

**File Structure**:
```
images/
├── reference_images/      # Scraped YouTube thumbnails
├── assets/               # User-uploaded images
│   ├── user_asset_1.jpg
│   ├── user_asset_2.jpg
│   └── ...
└── generated/            # Final generated thumbnails
    └── youtube_thumbnail.png
```

### Configuration
**File**: `youtube_thumbnail_agent/constants.py`

```python
GEMINI_MODEL = "gemini-2.5-flash-preview-04-17"
THUMBNAIL_IMAGE_SIZE = "1536x1024"  # YouTube format
IMAGE_ROOT_DIR = "images"
REFERENCE_IMAGES_DIR = "images/reference_images"
THUMBNAIL_ASSETS_DIR = "images/assets"
GENERATED_THUMBNAILS_DIR = "images/generated"
```

**Environment Variables** (`.env` file):
```
OPENAI_API_KEY=sk-...
GOOGLE_API_KEY=...
YOUTUBE_API_KEY=...
```

---

## Common Tasks & How to Accomplish Them

### Adding a New Agent
1. Create new directory under `sub_agents/new_agent/`
2. Create `agent.py` with agent definition
3. Create `tools/` subdirectory for any tools
4. Import and register in main `agent.py`:
   ```python
   from .sub_agents.new_agent.agent import new_agent

   sub_agents=[
       # ... existing agents
       new_agent,
   ]
   ```
5. Update root agent's instruction to explain delegation

### Modifying Analysis Logic
**Files to Update**:
- `sub_agents/thumbnail_analyzer_agent/tools/analyze_thumbnail.py` - Vision analysis
- `sub_agents/thumbnail_analyzer_agent/sub_agents/style_guide_generator_agent.py` - Guide generation

**Key Pattern**:
- Vision analysis happens in dedicated agent
- Findings accumulate in `tool_context.state`
- Style guide consolidates findings at end

### Improving Image Generation
**File**: `sub_agents/generate_image_agent/tools/create_image.py`

**Current Logic**:
- Detects previous thumbnail in state
- Checks for assets in `images/assets/`
- Uses `images.edit` if editing, `images.generate` if new
- Properly closes file handles (important!)

**To Enhance**:
- Add error retry logic with exponential backoff
- Implement image quality parameters
- Add logging for debugging
- Support additional image models

### Handling User Assets
Assets are handled automatically via:
1. `callbacks.py`: `before_model_callback` detects and saves images
2. `create_image.py`: Automatically finds and uses assets
3. User uploads images inline during prompt phase
4. Assets automatically incorporated in generation

**To Debug Asset Issues**:
- Check `images/assets/` for saved files
- Review callback console output (Image Callback logs)
- Verify asset file formats are supported (JPG, PNG, WEBP)

---

## Development Workflow

### Code Organization
- **Root agent** (`agent.py`): Orchestration only
- **Sub-agents**: Specialized functionality
- **Tools**: Concrete API/file operations
- **Callbacks**: Pre/post-processing hooks
- **Constants**: Centralized configuration

### Best Practices
1. **State Management**: Use `tool_context.state` for passing data between agents
2. **Error Handling**: Return dict with `status` and `message` from tools
3. **File Operations**: Use constants for paths, create dirs with `exist_ok=True`
4. **Agent Instructions**: Keep clear, separate concerns between phases
5. **Resource Cleanup**: Close files properly (see `create_image.py` patterns)

### Testing Pattern
Since automated tests were removed, use manual testing:
1. Test with actual YouTube channels (start with popular ones)
2. Verify thumbnail scraping (check `images/reference_images/`)
3. Verify analysis output (check generated style guide)
4. Test with and without user assets
5. Verify generated thumbnail quality

---

## Known Issues & Limitations

### Current Limitations
1. **No Test Coverage**: Manual testing only (tests were removed for simplification)
2. **Single Channel Analysis**: Analyzes one channel at a time (could support batching)
3. **Fixed Thumbnail Size**: Always generates 1536x1024 (could be parameterized)
4. **No Caching**: Re-analyzes thumbnails each run (could cache results)
5. **Limited Error Recovery**: Failed API calls don't retry (could add exponential backoff)

### Known Quirks
1. **Image Callback Logging**: Produces verbose console output (useful for debugging)
2. **File Cleanup**: User must manually delete `images/` between runs if needed
3. **Asset Naming**: Assets named sequentially by detection order, not upload order
4. **API Rate Limits**: May hit YouTube API limits with high call volume

### Resolved Issues
✅ **Image incorporation in LLM context** - Solved via `before_model_callback`
✅ **State management across agents** - Proper use of `tool_context.state`
✅ **File handling complexity** - Simplified with centralized paths
✅ **Multi-agent coordination** - Clean instruction-based delegation

---

## Performance & Optimization Notes

### Current Performance
- **Thumbnail Scraping**: ~5-10 seconds (5 thumbnails)
- **Thumbnail Analysis**: ~30-60 seconds (vision API calls)
- **Prompt Generation**: ~10-15 seconds
- **Image Generation**: ~30-60 seconds (OpenAI API)
- **Total Workflow**: ~2-3 minutes per thumbnail set

### Optimization Opportunities
1. **Parallel Processing**:
   - Could fetch thumbnails in parallel
   - Could analyze multiple thumbnails concurrently

2. **Caching**:
   - Cache style guides for repeated channels
   - Cache downloaded thumbnails

3. **API Optimization**:
   - Batch thumbnail downloads
   - Reuse Vision API responses

4. **Image Processing**:
   - Optimize image file sizes
   - Pre-process images for API compatibility

---

## Debugging & Troubleshooting

### Common Issues

**"OPENAI_API_KEY not found"**
- Ensure `.env` file exists with `OPENAI_API_KEY=sk-...`
- Check `.gitignore` prevents committing `.env`
- Verify key is valid and has image generation quota

**"YouTube channel not found"**
- Verify channel URL format is correct
- Check YouTube API key is valid and has quota
- Ensure channel is public (not private)

**"No assets found but expected assets"**
- Check `images/assets/` directory exists
- Verify image callback was triggered (check logs)
- Ensure inline images were properly attached to messages

**"Image generation failed"**
- Check `OPENAI_API_KEY` quota and rate limits
- Verify prompt text is valid and not too long
- Check asset files are readable (not corrupted)

### Debug Logging
Useful console output patterns:
```
[Image Callback] Processing for agent: ...     # Callback triggered
[Image Callback] Saved {N} images to ...       # Assets detected
[Image Callback] Found image #{N}              # Individual images
```

### Manual Testing Checklist
- [ ] Test with MrBeast channel (high-quality thumbnails)
- [ ] Test with TechLinked (different style)
- [ ] Test with no user assets
- [ ] Test with user assets uploaded
- [ ] Test iterative refinement (request changes)
- [ ] Verify final thumbnail quality matches style

---

## Future Development Roadmap

### Phase 1: Stability (Completed ✅)
- ✅ Core functionality working
- ✅ All APIs integrated
- ✅ Asset incorporation working
- ✅ Code cleaned and simplified

### Phase 2: Quality & Testing (Recommended Next)
- [ ] Add comprehensive unit tests
- [ ] Add integration tests for workflows
- [ ] Implement error scenario testing
- [ ] Add regression test suite
- [ ] Document error codes

### Phase 3: Features & Enhancement (Long-term)
- [ ] Support multiple thumbnail aspect ratios
- [ ] Batch generation mode
- [ ] Multi-channel analysis
- [ ] Style preset library
- [ ] A/B testing comparison
- [ ] Analytics on generated thumbnails

### Phase 4: Robustness & Deployment (Production)
- [ ] Retry logic with exponential backoff
- [ ] Comprehensive error messages
- [ ] Input validation framework
- [ ] Logging system
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Deployment documentation

### Phase 5: Performance & Scale (Advanced)
- [ ] Caching layer for analyses
- [ ] Parallel processing support
- [ ] API response optimization
- [ ] Image optimization
- [ ] Rate limit handling

---

## Resources & References

### Key Files
- **Main Entry**: `youtube_thumbnail_agent/agent.py`
- **Configuration**: `youtube_thumbnail_agent/constants.py`
- **Callbacks**: `youtube_thumbnail_agent/shared_lib/callbacks.py`
- **Image Gen**: `youtube_thumbnail_agent/sub_agents/generate_image_agent/tools/create_image.py`

### External APIs
- **Google ADK**: https://developers.google.com/addons/adk
- **Google Gemini API**: https://ai.google.dev/
- **OpenAI DALL-E**: https://platform.openai.com/docs/guides/images
- **YouTube Data API**: https://developers.google.com/youtube/v3

### ADK Patterns Used
- Standard Agent (orchestration)
- LLmAgent (tool-calling agents)
- SequentialAgent (ordered step execution)
- LoopAgent (iterative processing)
- Agent composition and delegation
- State management via tool_context
- Callback-based preprocessing

---

## Contributing Guidelines

### Code Style
- Follow PEP 8 Python conventions
- Use type hints where possible
- Keep functions focused and simple
- Add docstrings to public functions
- Use meaningful variable names

### Commit Messages
- Start with verb: "Add", "Fix", "Improve", "Refactor"
- Be specific about what changed
- Reference issue numbers if applicable
- Examples:
  - "Add thumbnail caching for repeated channels"
  - "Fix asset file handle leak in create_image"
  - "Improve error messages for API failures"

### Pull Request Process
1. Create feature branch: `claude/feature-name-<session-id>`
2. Make focused changes (one feature per PR)
3. Test thoroughly before submitting
4. Write clear PR description
5. Reference any related issues

### Code Review Focus
- Does it follow the architectural patterns?
- Are error cases handled?
- Is state management correct?
- Are file resources cleaned up?
- Does it match project style?

---

## License & Attribution

**License**: MIT (See LICENSE file)

**Created By**: Brandon Hancock
**Project**: adk-youtube-thumbnail-agent
**Repository**: https://github.com/yourusername/adk-youtube-thumbnail-agent

---

**End of CLAUDE.md**

Last updated: November 16, 2025
