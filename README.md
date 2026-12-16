# Two-position vocal plan audit

This repository is a small, dependency-free teaching tool for reviewing an explicit vocal plan before a two-character performance. It checks labels and intervals. It does not hear music, detect speakers or make an animal articulate words.

I am Leon Reed, maker of MyAIRap.video. AI assisted with this original code and documentation. All twelve local fixtures use invented words and synthetic timestamps. There are no customer records, copyrighted song lyrics, application credentials or production implementation files here.

## Why position labels matter

A reference can show two performers while a written plan says only "the singer". That ambiguity survives even if both identity photos are correct. Use stable position labels for the plan, then separately map those positions to the intended cast. "Left" and "right" refer to the reference viewer's perspective, not a performer's anatomical left and right.

The plan accepts four role values: left, right, both and instrumental. A short response belongs to a role just as a full line does. Instrumental records must not carry words; vocal records must carry nonblank words. The checker does not infer who should sing from the amount of text.

## Run the complete example

Save the block as `role_plan.py` and run `python role_plan.py`. Python 3 is sufficient. Expected output: `12 synthetic vocal-plan checks passed`. No packages, network or API credits are required.

```python
"""Validate an explicit two-position vocal plan, not an audio or lip-sync model."""
def audit_roles(cues, duration_ms, cast):
    if set(cast) != {'left', 'right'} or any(not str(v).strip() for v in cast.values()):
        raise ValueError('provide both cast labels')
    if type(duration_ms) is not int or duration_ms <= 0:
        raise ValueError('positive integer duration required')
    issues = []
    previous = -1
    for index, cue in enumerate(cues, 1):
        start, end = cue['start_ms'], cue['end_ms']
        if type(start) is not int or type(end) is not int or not 0 <= start < end <= duration_ms:
            issues.append((index, 'invalid_interval'))
            continue
        if start < previous:
            issues.append((index, 'out_of_order'))
        previous = start
        if cue['speaker'] not in ('left', 'right', 'both', 'instrumental'):
            issues.append((index, 'unknown_speaker'))
        if cue['speaker'] == 'instrumental' and cue['words'].strip():
            issues.append((index, 'instrumental_has_words'))
        if cue['speaker'] != 'instrumental' and not cue['words'].strip():
            issues.append((index, 'missing_words'))
    return issues

if __name__ == '__main__':
    cast = {'left':'performer A', 'right':'performer B'}
    base = {'start_ms':0, 'end_ms':500, 'speaker':'left', 'words':'Hello'}
    cases = [({}, []), ({'speaker':'right'}, []), ({'speaker':'both'}, []),
             ({'speaker':'instrumental','words':''}, []),
             ({'speaker':'third'}, [(1,'unknown_speaker')]),
             ({'speaker':'instrumental'}, [(1,'instrumental_has_words')]),
             ({'words':' '}, [(1,'missing_words')]),
             ({'end_ms':1001}, [(1,'invalid_interval')]),
             ({'start_ms':False}, [(1,'invalid_interval')]),
             ({'start_ms':600}, [(1,'invalid_interval')])]
    for change, expected in cases:
        assert audit_roles([{**base, **change}], 1000, cast) == expected
    assert audit_roles([{**base,'start_ms':500,'end_ms':900},base],1000,cast) == [(2,'out_of_order')]
    try:
        audit_roles([],1000,{'left':'only one'})
    except ValueError:
        pass
    else:
        raise AssertionError('missing right position')
    print('12 synthetic vocal-plan checks passed')
```

## Input contract and interpretation

Each cue is a dictionary with start_ms, end_ms, speaker and words. The two cast labels are required independently of whether both roles speak in every clip. Times must be integer milliseconds within the positive media duration. Python booleans are rejected as times. Records must be supplied in start-time order.

The function reports one-based cue indices. An unusable interval is reported before other fields on that row because it cannot establish meaningful ordering. This intentionally small validator expects the documented dictionary shape and text strings; callers should validate untrusted schemas separately. Overlapping vocals are not rejected: a duet or an ad-lib can overlap a lead. Overlap policy and transcription review are different jobs.

The synthetic checks exercise left, right, both and instrumental roles, an unknown role, contradictory instrumental text, missing words, an interval past the clip, a boolean timestamp, a backwards interval, ordering and an incomplete cast map. They do not establish model accuracy or measure any real video.

## Review after generation

Play the full recording while watching the intended role at each marked phrase. Log a wrong speaker, an absent mouth movement and a mismatched syllable separately. A correct left/right label is evidence about the plan, not proof that a generator followed it. Retain accepted limitations instead of replacing them with a general "passed" label.

The [fixed-soundtrack Character Swap workflow](https://myairap.video/character-swap) supplies the maker-owned product context. This independent example is not that site's SDK and is not a promise of exact choreography or perfect animal lip sync. Keep the original artifact and the review plan together so a later crop, edit or cast change can be assessed against what was actually requested.
