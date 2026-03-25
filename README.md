\version "2.24.0"

\header {
  title = "Prière en Ré mineur"
  composer = "Style classique liturgique"
}

global = {
  \key d \minor
  \time 4/4
  \tempo 4 = 60
}

soprano = \relative d'' {
  \global
  d4( e f2) |
  a4( g f e) |
  d2( f4 e) |
  d1 |
}

alto = \relative a' {
  \global
  a4( bes c2) |
  f4( e d c) |
  a2( c4 bes) |
  a1 |
}

tenor = \relative f' {
  \global
  f4( g a2) |
  c4( bes a g) |
  f2( a4 g) |
  f1 |
}

bass = \relative d {
  \global
  d2( a) |
  bes( c) |
  d( bes) |
  d1 |
}

lyrics = \lyricmode {
  Ô Sei -- gneur plein de ten -- dres -- se,
  En -- tends le cri de tes en -- fants,
  Nous le -- vons nos voix vers toi,
  A -- vec foi et con -- fian -- ce.
}

\score {
  <<
    \new ChoirStaff <<
      \new Staff = "Soprano" <<
        \new Voice = "sopranos" { \voiceOne \soprano }
      >>
      \new Lyrics \lyricsto "sopranos" { \lyrics }

      \new Staff = "Alto" <<
        \new Voice { \voiceTwo \alto }
      >>

      \new Staff = "Tenor" <<
        \clef "G_8"
        \new Voice { \voiceOne \tenor }
      >>

      \new Staff = "Bass" <<
        \clef bass
        \new Voice { \voiceTwo \bass }
      >>
    >>
  >>
  \layout { }
  \midi { }
}
