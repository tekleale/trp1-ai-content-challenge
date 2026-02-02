### Video Generation (Veo – Gemini)

Command executed:
uv run ai-content video --provider veo --style nature --prompt "Cinematic nature documentary scene" --duration 5

Result:
Video generation failed consistently.

Error:
module 'google.genai.types' has no attribute 'GenerateVideoConfig'

Investigation:
- The error originates from the Veo provider implementation.
- The provider references `google.genai.types.GenerateVideoConfig`, which is not present in the installed Google GenAI SDK.
- Retrying with different prompts and rerunning the command produced the same error, confirming this is not a CLI or configuration issue.

Conclusion:
This appears to be an upstream dependency mismatch where the repository expects a newer Google GenAI SDK than is currently available. The failure is provider-specific and not due to environment misconfiguration or incorrect command usage.
