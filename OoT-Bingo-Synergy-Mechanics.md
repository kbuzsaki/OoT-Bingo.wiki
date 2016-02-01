## Motivation

For the first part of this page I'm going to explain how synergy between goals is handled in
the v8.x generator, the problems with the v8.x synergy management, and the attempts made to fix
it in the initial v9 work. If you already know the mechanics here or simply aren't interested,
feel free to skip ahead to the "[Proposed v9 Synergy Mechanics](#proposed-v9-synergy-mechanics)"
section.

Even if you are familiar with the synergy mechanics, you might be interested in my charts
on the [most overrepresented goals](#top-5-most-overrepresented-goals), the
[most underrepresented goals](#top-5-most-underrepresented-goals), and the
[relationship between synergy conflicts and frequency](#relationship-between-synergy-and-frequency).

## Existing Synergy Mechanics

Here's how synergy has been implemented in the v8 generator and initial work on the v9 generator:

#### v8.x Synergy Mechanics

Goals have a list of synergy "types" or "categories" that they fall into. After filling in goals
in a row, the generator checks to see if the goals in that row share a synergy type. If they do,
the generator knows that the row will be significantly faster than the intended length of the
row and aborts.

In v8.x, aborting due to synergy will cause the generator to try to swap out one of the goals
in the row with a different goal of the same difficulty that doesn't have a synergy conflict.
If that fails, the generator will continue searching for a replacement goal looking at the
goals 1 difficulty higher. Eventually if too much of this "spill" occurs, the entire card will
be aborted and the generator will start over.

#### Problems with v8.x Synergy

The synergy handling mechanism used for v8.x is relatively effective at preventing rows from
having too much synergy and becoming unbalanced, but the measures that it takes to avoid having
goal synergy are a bit heavy handed.

By preventing any significant synergy between goals, the generator avoids creating cards that
might otherwise be balanced because it can't effectively determine whether they're balanced.
Many goals that have significant synergy with too many other goals never show up on cards because
they're always booted out in favor of less synergistic goals.

To illustrate this, I generated 10000 random cards and compared how often each goal showed up
with how often we would expect the goal to show up if there were no synergy conflicts. Then
I made lists of the top 5 most overrepresented and top 5 most underrepresented goals:

##### Top 5 Most Overrepresented Goals

| Goal                                    | # Occurrences         | % Overrepresented |
| --------------------------------------- | -------------------- | ----------------- |
| Beat Jabu-Jabu's Belly                  | 2958 (1183 expected) | 150%              |
| Defeat all Lizalfos in Dodongo's Cavern | 3922 (1630 expected) | 141%              |
| Bullet Bag (40)                         | 2735 (1233 expected) | 122%              |
| All 8 Death Mountain area Skulltulas    | 3879 (1755 expected) | 121%              |
| Forest Temple Boss Key                  | 2879 (1339 expected) | 116%              |

| Goal                                    | Synergies                  | # Conflicts |
| --------------------------------------- | -------------------------- | ----------- |
| Beat Jabu-Jabu's Belly                  | jabu                       | 13          |
| Defeat all Lizalfos in Dodongo's Cavern | dc                         | 6           |
| Bullet Bag (40)                         | deku, bulletbag            | 12          |
| All 8 Death Mountain area Skulltulas    | dmc                        | 11          |
| Forest Temple Boss Key                  | claimcheck, quiver, forest | 25          |

##### Top 5 Most Underrepresented Goals

| Goal                              | # Occurrences        | % Underrepresented |
| --------------------------------- | ------------------- | ------------------ |
| Water Medallion                   | 54 (1139 expected)  | 95%                |
| Forest Medallion                  | 61 (1010 expected)  | 94%                |
| Blue Potion                       | 162 (1405 expected) | 88%                |
| At least 4 songs                  | 164 (1405 expected) | 88%                |
| Get to the end of the Light Trial | 187 (1183 expected) | 84%                |

| Goal                              | Synergies                          | # Conflicts |
| --------------------------------- | ---------------------------------- | ----------- |
| Water Medallion                   | zl, lightarrow, water, atrade      | 47          |
| Forest Medallion                  | zl, pg, atrade, lightarrow, forest | 54          |
| Blue Potion                       | zl, atrade                         | 33          |
| At least 4 songs                  | zl, songs, atrade                  | 39          |
| Get to the end of the Light Trial | zl, ganon, strength                | 42          |

##### Relationship Between Synergy and Frequency

You can see a bit of a trend in the charts above. The goals with more representation than expected
tend to have fewer synergy types and synergy conflicts, while the goals with less representation
than expected tend to have more synergy types and conflicts. In particular, the Zelda's Lullaby and
Adult Trading Quest synergy types seem to have a lot of conflicts.

Here's a graph showing the general trend, where the vertical axis is how many synergy conflicts
a goal has and the vertical axis is the ratio of its actual occurrences to its expected occurrences
(further right means more occurrences than expected):

![Ratio of Expected to Actual Occurrences, Compared to Synergy Conflicts](http://i.imgur.com/bGLFZqx.png)

You can see a definite inverse relationship between how many synergy conflicts a goal has and how
much representation it gets on the cards. The data fits a curve a bit better than a line, so here's
another graph with a curve of best fit that also sets the Y-axis to be "proportional representation"--
the point at which we see a goal as much as we would expect from randomness.

![Percentage Over/Under Represented, Compared to Synergy Conflicts](http://i.imgur.com/lCO5gkK.png)

If you're interested, [here's the full spreadsheet of data used for the charts above.](https://goo.gl/aFzJ9Y)

#### v9 Work

With this knowledge in mind, a clear goal of the v9 generator is to improve the variety in goal
occurrences by reducing the effect that synergies have on goal frequency. Producing balanced
cards is important, but the existing synergy mechanics hamstring the generator's ability to produce
diverse cards.

In order to accomplish this, the generator has to be able to judge the effects of goal synergy
without resorting to immediately booting any goals that are too similar. It's okay for there to be
synergy between goals as long as the effective time saved from synergy is similar between all of the
rows.

Here's an example of Gombill's prototype for how to fix this. The types on the "Forest Medallion" goal
(difficulty 11) were converted from:

    types: ["forest", "lightarrow", "atrade", "zl", "pg"],
    subtypes: ["hearts"]

to

    types: { "forest": 4, "lightarrow": 6, "atrade": 6, "zl": 6, "pg": 4 },
    subtypes: { "hearts": 2 }

Instead of just a list of synergy types, the goal now has an associated "time save" for each type that
quantifies how much synergy there is between it and a goal that shares its type. Using this, the
generator can approximate how difficult and long a row is even if the goals share significant
synergy.

## Proposed v9 Synergy Mechanics

I think that Gombill's approach to quantifying how much time save synergy has is the right one.

In fact, I think we should take it a step further and define two kinds of synergy:

"**Goal** Synergy" and "**Row** Synergy"

"Goal Synergy" is the kind of synergy that we've tracked so far. It's a synergy between *any* two or
more goals and you only need those goals to benefit from it. An example might be the synergy between
"7 Maps" and "Map & Compass in Forest Temple".

"Row Synergy" is a different kind of synergy that only works when *all* of the goals in a row have
the synergy type. An example might be a row that contains only goals that can be completed as child
or only goals that don't require a bottle. This kind of synergy was partially tracked before in order
to prevent all-child rows from showing up on normal bingo boards, but otherwise hasn't been explored
much.
