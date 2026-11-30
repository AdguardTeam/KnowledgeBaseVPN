---
title: 피드백 보내기
sidebar_position: 2
---

## 문제 신고 또는 기능 제안

If you’ve found a bug in AdGuard VPN for Linux or want to suggest a new feature, here’s how to do it:

- Fill out the [feedback form](https://surveys.adguard.com/en/vpn_linux/form.html).
- [Create a GitHub issue](https://github.com/AdguardTeam/AdGuardVPNCLI/issues/new/choose). But before you do, check the [repository](https://github.com/AdguardTeam/AdGuardVPNCLI/issues?q=is%3Aissue) for similar issues.

:::note

If you want to support the implementation of a new feature or bugfix, you can vote for it on GitHub. To vote, just react with some emoji.

:::

## 로그 수집 및 전송

1. Enable debug logging by typing:

    `adguardvpn-cli config set-debug-logging on`

2. 문제를 재현하고 정확한 발생 시간을 기억해 보세요.

3. Wait a while, then archive the logs in the _Downloads_ or _Home_ folder by typing:

    `adguardvpn-cli export-logs`

    The logs will be downloaded by default to the application folder, the path to the logs will be written in the console.

4. Send the log file to [devteam@adguard.com](mailto:devteam@adguard.com). 오류가 발생한 시간을 지정하고 GitHub 이슈 링크 또는 번호(제목 옆에 #번호로 표시됨)를 첨부합니다. Alternatively, you can upload the log file to Google Drive and share it with [devteam@adguard.com](mailto:devteam@adguard.com). GitHub 문제에 파일 링크를 첨부하세요.

5. Disable debug logging by typing:

    `adguardvpn-cli config set-debug-logging off`

## Related articles

- [How to report a bug](/community-guides/report-a-bug/)
- [How to take a screenshot](/community-guides/take-screenshot/)
