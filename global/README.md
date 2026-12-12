# global: 모든 프로젝트에 적용하는 Claude Code 설정

- `CLAUDE.md`: 샤프심과 일할 때의 공통 규칙. `~/.claude/CLAUDE.md`가 이 파일을 가리키는 링크입니다.
- `hooks/explain-terms.sh`: 메시지마다 용어 설명 규칙을 붙이는 훅. 전역 `~/.claude/settings.json`의 `hooks.UserPromptSubmit`에서 부릅니다.

## 새 PC에서 연결하기

```bash
ln -s ~/workspace/sharpshim-skills/global/CLAUDE.md ~/.claude/CLAUDE.md
chmod +x ~/workspace/sharpshim-skills/global/hooks/explain-terms.sh
```

그리고 `~/.claude/settings.json`에 다음 훅을 넣습니다(`settings.json`은 이 저장소에 없으므로 손으로 넣어야 합니다).

```json
"hooks": {
  "UserPromptSubmit": [
    { "hooks": [ { "type": "command", "command": "~/workspace/sharpshim-skills/global/hooks/explain-terms.sh", "timeout": 5 } ] }
  ]
}
```
