# youtubedosa script

Publisher: 체인저스 캠퍼스

## Overview

This skills-only plugin helps video creators write Korean narration scripts for
foreign-reaction Hallyu videos. It supports two content types: Korean culture
and society (type A) and K-food (type B). The user supplies the topic, the
reference video URLs, and the dialogue with timestamps. The plugin then writes
a full script that separates on-screen subtitles (【자막】) from the narrator's
lines (【내레이션】), suggests a main title with three alternatives, and adds a
narration-only section ready for voice recording. The writing targets viewers
in their fifties and sixties and aims for about 4,500 to 5,500 Korean
characters excluding spaces (roughly ten minutes); actual runtime depends on
the clips and speaking speed. The plugin does not retrieve or download videos.

Install and enable the plugin in a supported Claude experience, then provide
your materials and ask for a script. For example:

> youtubedosa-script 스킬로 대본 적어줘. 주제 유형: B(K-푸드), 주제: 깻잎, 참고 영상: [URL과 대사·타임스탬프 붙여넣기]

Subtitles use only the dialogue and timestamps the user supplies. Comments,
statistics, and real-person stories are used only when supplied by the user or
confirmed through host-provided search; otherwise the script leaves an editor
note instead of inventing them.

## 한국어 안내

해외반응 한류콘텐츠(문화·사회 편 / K-푸드 편) 내레이션 대본을 작성합니다.
주제 유형, 주제, 참고 영상 URL과 대사·타임스탬프를 붙여 넣고
“youtubedosa-script 스킬로 대본 적어줘”라고 요청하세요.
【자막】과 【내레이션】을 구분한 원고, 대안 제목 3개, 녹음용 내레이션 전용 대본을 함께 제공합니다.
공백 제외 약 4,500~5,500자(10분 안팎)를 목표로 하며 실제 영상 길이는 달라질 수 있습니다.

## Data and connections

The package contains instructions and static documentation only. It has no MCP
server, executable scripts, API keys, login system, publisher-controlled storage,
or publisher-controlled telemetry. Input and output are handled by Claude under
the user's account and the applicable Anthropic terms. Optional host-provided
search may process queries according to that feature's terms. Do not submit
sensitive personal information. Publisher-side student authentication is not
implemented.

## License

See LICENSE for the custom limited-use license. Using the plugin to generate
scripts, editing generated scripts, and commercial video production are
permitted, subject to third-party rights. Modification and redistribution of
the instructions or plugin package require prior written permission. Sharing a
link to the authorized listing is permitted. The public source can be inspected;
this package does not restrict installation to students or technically prevent
copying.
