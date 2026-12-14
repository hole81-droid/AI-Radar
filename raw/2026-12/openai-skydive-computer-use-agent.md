# Skydive: OpenAI's Desktop AI Agent

> 원문: https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime (2026-12-14 WebFetch)
> 2차 보도: https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/

## What It Is

Skydive is a persistent audio-visual agent integrated into ChatGPT's macOS desktop
app that accepts voice commands and executes tasks across local applications by
monitoring continuous screen video and controlling the mouse and keyboard in real
time.

## Technical Architecture

**Model & Streaming**: The system runs exclusively on GPT-6.1 Terra and operates via
parallel streaming rather than sequential screenshot loops. It simultaneously
processes live video feeds, raw audio tokens, and executes actions, enabling the
model to understand temporal progression and begin acting before users finish
speaking.

**Speed Improvements**: Skydive achieves 17x faster response times on Default tier
and 26x faster on Fastest tier compared to existing GPT-6.1 Terra computer-use
features. On OSWorld 2.1 benchmarks, it completes tasks in roughly 2 minutes versus
11 minutes previously — a 5x improvement.

## Rollout & Access

- Launch: Monday at 11:00 AM PT (2026-12-14)
- Initial availability: ChatGPT Pro subscribers (outside EEA, UK, Switzerland) and
  Business Premium customers globally
- Future: Windows support and Enterprise access coming later
- Usage allowances (weekly): Pro 100 offers 5 hours; Pro 500 Default provides 25
  hours; Pro 500 Fastest allows 2.7 hours

## Privacy Claims

OpenAI states video and audio are not retained by OpenAI. However, text transcripts,
screen summaries, and action logs are retained for 30 days when safety systems flag
concerns.

## Safety & Override Mechanisms

- Physical mouse movement immediately overrides the agent
- On-screen stop button, keyboard shortcuts, or double-tapping Escape halts sessions
- Real-time safety probes inspect tokens before execution
- Consequential actions (deletions, messages) receive human review before completion

## Additional capability (9to5mac)

Skydive can circle the button you need to click on screen, e.g. inside a photo
editing app. Users can switch between text and voice mid-session.
