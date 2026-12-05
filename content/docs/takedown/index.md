---
title: "Handling takedown notices"
weight: 8
summary: Response templates for public Piped instance maintainers.
---

# Handling takedown notices

If you operate a public Piped instance, you may receive a copyright or other content-removal notice. Keep a record of the notice, the affected URLs, and any action you take. Verify the exact URLs and the content available through your instance before responding.

The templates below are starting points and should be adapted to the notice, your jurisdiction, and the hosting arrangement. They do not replace advice from a qualified legal professional.

## Template: request missing information

Use this when the notice does not identify the affected content or the rights holder clearly.

```text
Hello,

We received your notice on [DATE] concerning [INSTANCE URL].

To review the request, please provide:

1. The exact URL(s) on this instance covered by the notice.
2. The copyrighted work(s) or other content identified in the notice.
3. The rights holder or organization you represent and your contact details.
4. A statement that you have a good-faith belief that the use described is not authorized by the rights holder, its agent, or the law.
5. A statement, under penalty of perjury where applicable, that the information in the notice is accurate and that you are authorized to act on behalf of the rights holder.

Please send the requested information to [CONTACT EMAIL]. We will review the clarified notice and determine what action, if any, is appropriate for this instance.

Regards,
[NAME]
[INSTANCE URL]
```

## Template: response concerning upstream video content

Use this after checking that the identified video is retrieved from YouTube and is not stored as a persistent copy by your instance.

```text
Hello,

We reviewed your notice concerning [EXACT INSTANCE URLS].

Piped is a frontend for YouTube. This instance retrieves video metadata and streams from YouTube on demand and does not maintain a persistent copy of the underlying video files. If the content is removed or made unavailable on YouTube, it will generally no longer be available through this instance.

For content hosted by YouTube, please also submit your report through YouTube's copyright notification process so that it can be reviewed by the service that hosts the source material. If your complaint concerns content stored or cached directly by this instance, or a service other than the YouTube video identified above, please provide the additional details and the relevant URL so that we can investigate that specific material.

We may limit access to the identified instance URLs while reviewing the request or where required by the hosting provider or applicable law.

Regards,
[NAME]
[INSTANCE URL]
```

## Template: acknowledgement of action

```text
Hello,

We have reviewed your notice dated [DATE] and taken the following action on [DATE]:

[DESCRIBE THE URLS BLOCKED, CACHE ENTRIES REMOVED, OR OTHER ACTION TAKEN]

Please note that changes at the upstream source may also affect whether this content remains available through the instance.

Regards,
[NAME]
[INSTANCE URL]
```
