// Sanctuary Bible App — AuDHD-friendly, mobile-first
// Translation: World English Bible (WEB) — Public Domain
// All personal data stored locally. Nothing shared.

import { useState, useEffect, useCallback, useMemo } from "react";

// ─────────────────────────────────────────────────────────────────────────────
// BIBLE BOOK MANIFEST — All 66 books, structured for easy translation swap
// ─────────────────────────────────────────────────────────────────────────────
const BIBLE_BOOKS = [
  { id:"GEN",name:"Genesis",ch:50,t:"OT"},{ id:"EXO",name:"Exodus",ch:40,t:"OT"},
  { id:"LEV",name:"Leviticus",ch:27,t:"OT"},{ id:"NUM",name:"Numbers",ch:36,t:"OT"},
  { id:"DEU",name:"Deuteronomy",ch:34,t:"OT"},{ id:"JOS",name:"Joshua",ch:24,t:"OT"},
  { id:"JDG",name:"Judges",ch:21,t:"OT"},{ id:"RUT",name:"Ruth",ch:4,t:"OT"},
  { id:"1SA",name:"1 Samuel",ch:31,t:"OT"},{ id:"2SA",name:"2 Samuel",ch:24,t:"OT"},
  { id:"1KI",name:"1 Kings",ch:22,t:"OT"},{ id:"2KI",name:"2 Kings",ch:25,t:"OT"},
  { id:"1CH",name:"1 Chronicles",ch:29,t:"OT"},{ id:"2CH",name:"2 Chronicles",ch:36,t:"OT"},
  { id:"EZR",name:"Ezra",ch:10,t:"OT"},{ id:"NEH",name:"Nehemiah",ch:13,t:"OT"},
  { id:"EST",name:"Esther",ch:10,t:"OT"},{ id:"JOB",name:"Job",ch:42,t:"OT"},
  { id:"PSA",name:"Psalms",ch:150,t:"OT"},{ id:"PRO",name:"Proverbs",ch:31,t:"OT"},
  { id:"ECC",name:"Ecclesiastes",ch:12,t:"OT"},{ id:"SNG",name:"Song of Solomon",ch:8,t:"OT"},
  { id:"ISA",name:"Isaiah",ch:66,t:"OT"},{ id:"JER",name:"Jeremiah",ch:52,t:"OT"},
  { id:"LAM",name:"Lamentations",ch:5,t:"OT"},{ id:"EZK",name:"Ezekiel",ch:48,t:"OT"},
  { id:"DAN",name:"Daniel",ch:12,t:"OT"},{ id:"HOS",name:"Hosea",ch:14,t:"OT"},
  { id:"JOL",name:"Joel",ch:3,t:"OT"},{ id:"AMO",name:"Amos",ch:9,t:"OT"},
  { id:"OBA",name:"Obadiah",ch:1,t:"OT"},{ id:"JON",name:"Jonah",ch:4,t:"OT"},
  { id:"MIC",name:"Micah",ch:7,t:"OT"},{ id:"NAM",name:"Nahum",ch:3,t:"OT"},
  { id:"HAB",name:"Habakkuk",ch:3,t:"OT"},{ id:"ZEP",name:"Zephaniah",ch:3,t:"OT"},
  { id:"HAG",name:"Haggai",ch:2,t:"OT"},{ id:"ZEC",name:"Zechariah",ch:14,t:"OT"},
  { id:"MAL",name:"Malachi",ch:4,t:"OT"},
  { id:"MAT",name:"Matthew",ch:28,t:"NT"},{ id:"MRK",name:"Mark",ch:16,t:"NT"},
  { id:"LUK",name:"Luke",ch:24,t:"NT"},{ id:"JHN",name:"John",ch:21,t:"NT"},
  { id:"ACT",name:"Acts",ch:28,t:"NT"},{ id:"ROM",name:"Romans",ch:16,t:"NT"},
  { id:"1CO",name:"1 Corinthians",ch:16,t:"NT"},{ id:"2CO",name:"2 Corinthians",ch:13,t:"NT"},
  { id:"GAL",name:"Galatians",ch:6,t:"NT"},{ id:"EPH",name:"Ephesians",ch:6,t:"NT"},
  { id:"PHP",name:"Philippians",ch:4,t:"NT"},{ id:"COL",name:"Colossians",ch:4,t:"NT"},
  { id:"1TH",name:"1 Thessalonians",ch:5,t:"NT"},{ id:"2TH",name:"2 Thessalonians",ch:3,t:"NT"},
  { id:"1TI",name:"1 Timothy",ch:6,t:"NT"},{ id:"2TI",name:"2 Timothy",ch:4,t:"NT"},
  { id:"TIT",name:"Titus",ch:3,t:"NT"},{ id:"PHM",name:"Philemon",ch:1,t:"NT"},
  { id:"HEB",name:"Hebrews",ch:13,t:"NT"},{ id:"JAS",name:"James",ch:5,t:"NT"},
  { id:"1PE",name:"1 Peter",ch:5,t:"NT"},{ id:"2PE",name:"2 Peter",ch:3,t:"NT"},
  { id:"1JN",name:"1 John",ch:5,t:"NT"},{ id:"2JN",name:"2 John",ch:1,t:"NT"},
  { id:"3JN",name:"3 John",ch:1,t:"NT"},{ id:"JUD",name:"Jude",ch:1,t:"NT"},
  { id:"REV",name:"Revelation",ch:22,t:"NT"},
];

// ─────────────────────────────────────────────────────────────────────────────
// VERSE DATA — World English Bible (Public Domain)
// Key chapters bundled; full Bible loads from API in production
// Structure: { summary, plainEnglish, verses[], crossRefs[], reflection }
// ─────────────────────────────────────────────────────────────────────────────
const CHAPTERS = {
  "PSA.23": {
    summary: "A beloved poem about trust and peace — God as a caring shepherd who walks with us even in the darkest places.",
    plainEnglish: "David compares God to a shepherd who takes loving care of his sheep. He's saying: God provides for me, guides me, and stays close even when life is scary or dark. No matter what happens, he doesn't leave.",
    verses: [
      {v:1, text:"Yahweh is my shepherd; I shall lack nothing."},
      {v:2, text:"He makes me lie down in green pastures. He leads me beside still waters."},
      {v:3, text:"He restores my soul. He guides me in the paths of righteousness for his name's sake."},
      {v:4, text:"Even though I walk through the valley of the shadow of death, I will fear no evil, for you are with me. Your rod and your staff, they comfort me."},
      {v:5, text:"You prepare a table before me in the presence of my enemies. You anoint my head with oil. My cup runs over."},
      {v:6, text:"Surely goodness and loving kindness shall follow me all the days of my life, and I will dwell in Yahweh's house forever."},
    ],
    crossRefs: ["John 10:11", "Psalm 27:1", "Isaiah 40:11", "Matthew 11:28"],
    reflection: "Is there a part of your life right now where you need to feel cared for? What would it look like to simply let yourself be led?",
    pronunciations: [{ word: "Yahweh", say: "YAH-way", meaning: "God's personal name in Hebrew" }],
  },
  "PSA.46": {
    summary: "A song of confidence written during a time of chaos — God is a safe place when everything feels unstable.",
    plainEnglish: "The psalm writers remind themselves that even when the world feels like it's falling apart — earthquakes, floods, wars — God is a steady refuge. 'Be still' isn't a command to relax; it's an invitation to stop striving and remember who God is.",
    verses: [
      {v:1, text:"God is our refuge and strength, a very present help in trouble."},
      {v:2, text:"Therefore we won't be afraid, though the earth changes, though the mountains are shaken into the heart of the seas;"},
      {v:3, text:"though its waters roar and are troubled, though the mountains tremble with their swelling."},
      {v:4, text:"There is a river, the streams of which make the city of God glad — the holy place of the Most High's tents."},
      {v:5, text:"God is in the middle of her. She shall not be moved. God will help her at dawn."},
      {v:10, text:"\"Be still, and know that I am God. I will be exalted among the nations. I will be exalted in the earth.\""},
      {v:11, text:"Yahweh of Armies is with us. The God of Jacob is our refuge."},
    ],
    crossRefs: ["Isaiah 41:10", "Psalm 23:4", "Nahum 1:7"],
    reflection: "What feels most unsteady in your life right now? What would it feel like to have somewhere safe to go?",
  },
  "PHP.4": {
    summary: "Paul writes from prison — which makes his joy surprising. He shares a guide for peace, contentment, and where to put your thoughts.",
    plainEnglish: "Paul wrote this letter while locked up, which makes his cheerfulness remarkable. He tells friends not to be anxious — bring everything to God in prayer. Then comes one of the Bible's most comforting promises: a peace beyond understanding will guard your heart. He also offers a practical mental exercise: focus your attention on what is true, good, and beautiful.",
    verses: [
      {v:4, text:"Rejoice in the Lord always! Again I will say: Rejoice!"},
      {v:5, text:"Let your gentleness be known to all men. The Lord is near."},
      {v:6, text:"In nothing be anxious, but in everything, by prayer and petition with thanksgiving, let your requests be made known to God."},
      {v:7, text:"And the peace of God, which surpasses all understanding, will guard your hearts and your thoughts in Christ Jesus."},
      {v:8, text:"Finally, brothers, whatever things are true, whatever things are honorable, whatever things are just, whatever things are pure, whatever things are lovely, whatever things are of good report: if there is any virtue and if there is any praise, think about these things."},
      {v:11, text:"I have learned, in whatever state I am, to be content in it."},
      {v:12, text:"I know how to be humbled, and I know also how to abound. In everything and in all things I have learned the secret both to be filled and to be hungry, both to abound and to be in need."},
      {v:13, text:"I can do all things through Christ who strengthens me."},
      {v:19, text:"My God will supply every need of yours according to his riches in glory in Christ Jesus."},
    ],
    crossRefs: ["Matthew 6:25-34", "Isaiah 26:3", "1 Peter 5:7", "Psalm 4:8"],
    reflection: "What is one worry you could try handing over to God today — even just for a few minutes? What would you say if you simply told him what you need?",
  },
  "ISA.40": {
    summary: "A message of comfort to people who are exhausted and feel forgotten. God never tires — and he renews the strength of those who wait.",
    plainEnglish: "Isaiah speaks to people who are worn out and wondering if God has stopped paying attention. The answer is no. God doesn't get tired. He understands. And when we're depleted — physically, emotionally, spiritually — he offers renewal. The eagle image is about getting your strength back after it's been completely drained.",
    verses: [
      {v:1, text:"\"Comfort, comfort my people,\" says your God."},
      {v:27, text:"Why do you say, Jacob, and why do you speak, Israel, \"My way is hidden from Yahweh, and the justice due me is disregarded by my God\"?"},
      {v:28, text:"Haven't you known? Haven't you heard? The everlasting God, Yahweh, the Creator of the ends of the earth, doesn't faint. He isn't weary. His understanding is unsearchable."},
      {v:29, text:"He gives power to the weak. He increases the strength of him who has no might."},
      {v:30, text:"Even the youths faint and get weary, and the young men utterly fall;"},
      {v:31, text:"but those who wait for Yahweh will renew their strength. They will mount up with wings like eagles. They will run and not be weary. They will walk and not faint."},
    ],
    crossRefs: ["Psalm 46:1", "Matthew 11:28-30", "Romans 8:37", "Psalm 23:3"],
    reflection: "Do you feel tired right now — in body, mind, or spirit? What might it look like to 'wait on God' today, even in a very small, quiet way?",
  },
  "MAT.11": {
    summary: "Jesus offers a direct, tender invitation to anyone who is carrying heavy burdens — and promises rest.",
    plainEnglish: "People in Jesus's time were exhausted by endless religious rules and the weight of impossible expectations. Jesus says: come to me instead. I'm not like that. I won't crush you with demands. My way is gentle. You can actually rest with me — not just physically, but deeply, in your soul.",
    verses: [
      {v:25, text:"At that time, Jesus answered, \"I thank you, Father, Lord of heaven and earth, that you hid these things from the wise and understanding, and revealed them to little children."},
      {v:28, text:"\"Come to me, all you who labor and are heavily burdened, and I will give you rest."},
      {v:29, text:"Take my yoke upon you and learn from me, for I am gentle and humble in heart; and you will find rest for your souls."},
      {v:30, text:"For my yoke is easy, and my burden is light.\""},
    ],
    crossRefs: ["Psalm 55:22", "1 Peter 5:7", "Hebrews 4:9-11", "Psalm 23:2"],
    reflection: "What burden feels heaviest right now — a relationship, a task, an expectation, a fear? Can you picture setting it down, even for a moment?",
  },
  "ROM.8": {
    summary: "One of the most powerful chapters in the entire Bible — about freedom, the Holy Spirit, and the unbreakable love of God.",
    plainEnglish: "Paul writes that if you belong to God, there is no guilty verdict against you — zero condemnation. Even when we don't know what to pray, the Spirit prays for us in ways words can't capture. Then comes the conclusion: nothing in all of existence — not death, not fear, not anything — can cut you off from God's love. Nothing.",
    verses: [
      {v:1, text:"There is therefore now no condemnation to those who are in Christ Jesus, who don't walk according to the flesh, but according to the Spirit."},
      {v:2, text:"For the law of the Spirit of life in Christ Jesus has made me free from the law of sin and of death."},
      {v:15, text:"For you didn't receive the spirit of bondage again to fear, but you received the Spirit of adoption, by whom we cry, \"Abba! Father!\""},
      {v:26, text:"In the same way, the Spirit also helps our weaknesses, for we don't know how to pray as we ought. But the Spirit himself makes intercession for us with groanings which can't be uttered."},
      {v:28, text:"We know that all things work together for good for those who love God, for those who are called according to his purpose."},
      {v:35, text:"Who shall separate us from the love of Christ? Could oppression, or anguish, or persecution, or famine, or nakedness, or peril, or sword?"},
      {v:37, text:"No, in all these things, we are more than conquerors through him who loved us."},
      {v:38, text:"For I am persuaded that neither death, nor life, nor angels, nor principalities, nor things present, nor things to come, nor powers,"},
      {v:39, text:"nor height, nor depth, nor any other created thing will be able to separate us from God's love which is in Christ Jesus our Lord."},
    ],
    crossRefs: ["John 3:17", "Psalm 34:18", "Isaiah 41:10", "Philippians 4:7"],
    reflection: "Is there something making you feel cut off from God right now — guilt, doubt, exhaustion, numbness? What would it mean to truly believe that nothing can break that connection?",
  },
  "JHN.3": {
    summary: "A late-night conversation about spiritual new life — and the most quoted verse in the Bible about God's love for the world.",
    plainEnglish: "A religious leader named Nicodemus secretly visited Jesus at night with honest questions. Jesus tells him something surprising: experiencing God's kingdom requires a kind of inner renewal — being spiritually 'born again.' Then comes verse 16, one of the most famous lines in scripture: God loves the world so much that he sent Jesus — and his goal isn't to judge people, but to save them.",
    verses: [
      {v:1, text:"Now there was a man of the Pharisees named Nicodemus, a ruler of the Jews."},
      {v:2, text:"He came to Jesus by night and said to him, \"Rabbi, we know that you are a teacher come from God, for no one can do these signs that you do unless God is with him.\""},
      {v:3, text:"Jesus answered him, \"Most certainly I tell you, unless one is born anew, he can't see God's Kingdom.\""},
      {v:14, text:"As Moses lifted up the serpent in the wilderness, even so must the Son of Man be lifted up,"},
      {v:15, text:"that whoever believes in him should not perish, but have eternal life."},
      {v:16, text:"For God so loved the world, that he gave his only born Son, that whoever believes in him should not perish, but have eternal life."},
      {v:17, text:"For God didn't send his Son into the world to judge the world, but that the world should be saved through him."},
    ],
    crossRefs: ["Romans 8:1", "1 John 4:9", "Isaiah 45:22", "Ephesians 2:8"],
    reflection: "What does it mean to you that God's first purpose is to save, not to condemn? Does that feel easy or hard to hold onto today?",
    pronunciations: [{ word: "Nicodemus", say: "nik-oh-DEE-mus", meaning: "A respected Jewish religious teacher" }],
  },
  "PSA.139": {
    summary: "A profound meditation on how completely and intimately God knows each of us — and still chooses to be present.",
    plainEnglish: "David reflects on the astonishing reality that God knows him completely — every thought, word, movement, and even things not yet said. Rather than finding this scary, David finds it comforting. God shaped him before he was born. There's nowhere he could go where God wouldn't be there. The psalm ends with an invitation: God, search me. I want to be known.",
    verses: [
      {v:1, text:"Yahweh, you have searched me and known me."},
      {v:2, text:"You know my sitting down and my rising up. You perceive my thoughts from afar."},
      {v:3, text:"You search out my path and my lying down, and you are acquainted with all my ways."},
      {v:7, text:"Where could I go from your Spirit? Or where could I flee from your presence?"},
      {v:8, text:"If I ascend up into heaven, you are there. If I make my bed in Sheol, behold, you are there!"},
      {v:13, text:"For you formed my inmost being. You knit me together in my mother's womb."},
      {v:14, text:"I will give thanks to you, for I am fearfully and wonderfully made. Your works are wonderful. My soul knows that very well."},
      {v:23, text:"Search me, God, and know my heart. Try me, and know my thoughts."},
      {v:24, text:"See if there is any wicked way in me, and lead me in the everlasting way."},
    ],
    crossRefs: ["Jeremiah 1:5", "Psalm 23:4", "Romans 8:38-39"],
    reflection: "Does the idea of being fully known by God feel comforting, scary, or somewhere in between? Why do you think that is?",
  },
  "EPH.2": {
    summary: "Paul explains that salvation is a gift — not something earned — and that we were made for good things.",
    plainEnglish: "Paul writes that we're saved by grace — God's kindness — not by anything we do or earn. This is one of the clearest statements in the Bible that faith, not performance, is the foundation. He ends with a beautiful line: we were created to do good things. Not to earn our place, but because it's what we were made for.",
    verses: [
      {v:4, text:"But God, being rich in mercy, for his great love with which he loved us,"},
      {v:5, text:"even when we were dead through our trespasses, made us alive together with Christ — by grace you have been saved —"},
      {v:8, text:"for by grace you have been saved through faith, and that not of yourselves; it is the gift of God,"},
      {v:9, text:"not of works, that no one would boast."},
      {v:10, text:"For we are his workmanship, created in Christ Jesus for good works, which God prepared before that we would walk in them."},
    ],
    crossRefs: ["Romans 3:23-24", "Titus 3:5", "John 3:16"],
    reflection: "If you couldn't earn God's love through effort or behavior, what would change about how you relate to him — or to yourself?",
  },
  "1JN.4": {
    summary: "A letter about love — where it comes from, what it looks like, and why it casts out fear.",
    plainEnglish: "John, who was one of Jesus's closest friends, writes that love comes from God. God IS love — not just loving, but love itself. Because of that, when we love each other we're actually connected to something divine. And perfect love, John says, casts out fear. Fear of punishment dissolves when you understand that you are already loved completely.",
    verses: [
      {v:7, text:"Beloved, let's love one another, for love is from God; and everyone who loves has been born of God and knows God."},
      {v:8, text:"He who doesn't love doesn't know God, for God is love."},
      {v:9, text:"By this God's love was revealed in us, that God has sent his only born Son into the world that we might live through him."},
      {v:10, text:"In this is love, not that we loved God, but that he loved us, and sent his Son as the atoning sacrifice for our sins."},
      {v:16, text:"We know and have believed the love which God has for us. God is love, and he who remains in love remains in God, and God remains in him."},
      {v:18, text:"There is no fear in love; but perfect love casts out fear, because fear has punishment. He who fears is not made perfect in love."},
      {v:19, text:"We love him, because he first loved us."},
    ],
    crossRefs: ["John 3:16", "Romans 8:38-39", "1 Corinthians 13"],
    reflection: "Is there a fear in your life that might start to loosen if you really believed you were already completely loved?",
  },
};

// ─────────────────────────────────────────────────────────────────────────────
// EMOTION CATEGORIES — "I need..." discovery
// ─────────────────────────────────────────────────────────────────────────────
const EMOTIONS = [
  { id:"anxiety", label:"Anxiety", emoji:"🌊", color:"#7BA7BC", desc:"When your mind won't slow down",
    verses:[{ref:"PHP.4",display:"Philippians 4:6-7",preview:"Don't be anxious about anything…"},{ref:"MAT.11",display:"Matthew 11:28-30",preview:"Come to me, all who are weary…"},{ref:"PSA.23",display:"Psalm 23",preview:"Even in the darkest valley, I won't be afraid…"}]},
  { id:"rest", label:"Rest & Burnout", emoji:"🌙", color:"#9B8BB4", desc:"When you're completely exhausted",
    verses:[{ref:"MAT.11",display:"Matthew 11:28-30",preview:"I will give you rest…"},{ref:"ISA.40",display:"Isaiah 40:28-31",preview:"They will soar on wings like eagles…"},{ref:"PSA.46",display:"Psalm 46:10",preview:"Be still, and know that I am God…"}]},
  { id:"fear", label:"Fear", emoji:"🕯️", color:"#C4956A", desc:"When something feels scary",
    verses:[{ref:"ISA.40",display:"Isaiah 40:28-31",preview:"He gives strength to the weary…"},{ref:"PSA.23",display:"Psalm 23:4",preview:"I will fear no evil, for you are with me…"},{ref:"ROM.8",display:"Romans 8:38-39",preview:"Nothing can separate us from God's love…"}]},
  { id:"loneliness", label:"Loneliness", emoji:"🌿", color:"#7A9E7E", desc:"When you feel alone or unseen",
    verses:[{ref:"PSA.139",display:"Psalm 139:7-14",preview:"Where could I go from your presence?…"},{ref:"PSA.23",display:"Psalm 23",preview:"You are with me…"},{ref:"ROM.8",display:"Romans 8:38-39",preview:"Nothing can separate us from God's love…"}]},
  { id:"hope", label:"Hope", emoji:"🌅", color:"#D4956A", desc:"When you need something to hold onto",
    verses:[{ref:"ISA.40",display:"Isaiah 40:28-31",preview:"They will soar on wings like eagles…"},{ref:"ROM.8",display:"Romans 8:28",preview:"All things work together for good…"},{ref:"JHN.3",display:"John 3:16-17",preview:"God so loved the world…"}]},
  { id:"forgiveness", label:"Forgiveness", emoji:"🕊️", color:"#B5C4B1", desc:"Receiving or giving forgiveness",
    verses:[{ref:"ROM.8",display:"Romans 8:1",preview:"There is no condemnation…"},{ref:"JHN.3",display:"John 3:17",preview:"God didn't come to condemn…"},{ref:"EPH.2",display:"Ephesians 2:8-9",preview:"Saved by grace, not by works…"}]},
  { id:"purpose", label:"Purpose", emoji:"✨", color:"#C9B06B", desc:"When you're wondering why you're here",
    verses:[{ref:"EPH.2",display:"Ephesians 2:10",preview:"We are his workmanship, made for good things…"},{ref:"PHP.4",display:"Philippians 4:13",preview:"I can do all things through Christ…"},{ref:"ROM.8",display:"Romans 8:28",preview:"Called according to his purpose…"}]},
  { id:"overstimulation", label:"Overstimulation", emoji:"🧘", color:"#A8BDC5", desc:"When everything is too much",
    verses:[{ref:"PSA.23",display:"Psalm 23:2",preview:"He leads me beside still waters…"},{ref:"MAT.11",display:"Matthew 11:28-30",preview:"My burden is light…"},{ref:"PSA.46",display:"Psalm 46:10",preview:"Be still, and know that I am God…"}]},
  { id:"grief", label:"Grief & Loss", emoji:"🌧️", color:"#8FA3B1", desc:"When you're hurting deeply",
    verses:[{ref:"PSA.23",display:"Psalm 23:4",preview:"Even in the darkest valley…"},{ref:"ROM.8",display:"Romans 8:26",preview:"The Spirit intercedes when we can't find words…"},{ref:"PSA.46",display:"Psalm 46:1",preview:"God is our refuge and strength…"}]},
  { id:"anger", label:"Anger", emoji:"🌋", color:"#C47A6B", desc:"When you're frustrated or furious",
    verses:[{ref:"PHP.4",display:"Philippians 4:6-7",preview:"Bring it to God in prayer…"},{ref:"PSA.46",display:"Psalm 46:10",preview:"Be still, and know that I am God…"}]},
  { id:"numbness", label:"Numbness", emoji:"🌫️", color:"#A5A5A5", desc:"When you can't feel anything",
    verses:[{ref:"ROM.8",display:"Romans 8:26",preview:"The Spirit helps when we don't have words…"},{ref:"ISA.40",display:"Isaiah 40:28-31",preview:"He understands even when we don't…"}]},
  { id:"motivation", label:"Motivation", emoji:"🚀", color:"#8BB4A0", desc:"When you need a gentle push",
    verses:[{ref:"PHP.4",display:"Philippians 4:13",preview:"I can do all things through Christ…"},{ref:"ISA.40",display:"Isaiah 40:31",preview:"They will run and not be weary…"},{ref:"EPH.2",display:"Ephesians 2:10",preview:"We were made for good things…"}]},
  { id:"identity", label:"Identity", emoji:"🪞", color:"#C4A5C4", desc:"When you wonder if you matter or belong",
    verses:[{ref:"PSA.139",display:"Psalm 139:13-14",preview:"You are fearfully and wonderfully made…"},{ref:"EPH.2",display:"Ephesians 2:10",preview:"We are God's workmanship…"},{ref:"1JN.4",display:"1 John 4:19",preview:"We love because he first loved us…"}]},
  { id:"love", label:"Feeling Loved", emoji:"💛", color:"#D4C06A", desc:"When you need to be reminded you're loved",
    verses:[{ref:"1JN.4",display:"1 John 4:7-10",preview:"God is love…"},{ref:"ROM.8",display:"Romans 8:38-39",preview:"Nothing can separate us from his love…"},{ref:"JHN.3",display:"John 3:16",preview:"God so loved the world…"}]},
];

// ─────────────────────────────────────────────────────────────────────────────
// KEYWORD SEARCH MAP
// ─────────────────────────────────────────────────────────────────────────────
const KEYWORDS = {
  anxiety:"PHP.4", anxious:"PHP.4", worry:"PHP.4", worried:"PHP.4", panic:"PHP.4",
  peace:"PHP.4", content:"PHP.4", contentment:"PHP.4",
  rest:"MAT.11", tired:"MAT.11", weary:"MAT.11", burden:"MAT.11", heavy:"MAT.11",
  exhausted:"ISA.40", strength:"ISA.40", eagle:"ISA.40", faint:"ISA.40", renew:"ISA.40",
  love:"JHN.3", salvation:"JHN.3", eternal:"JHN.3", saved:"JHN.3", born:"JHN.3",
  shepherd:"PSA.23", valley:"PSA.23", "psalm 23":"PSA.23", shadow:"PSA.23",
  condemnation:"ROM.8", conquer:"ROM.8", separate:"ROM.8", nothing:"ROM.8",
  fear:"PSA.23", afraid:"PSA.23", dark:"PSA.23",
  still:"PSA.46", refuge:"PSA.46", help:"PSA.46", trouble:"PSA.46",
  known:"PSA.139", knit:"PSA.139", wonderful:"PSA.139", searched:"PSA.139",
  grace:"EPH.2", gift:"EPH.2", works:"EPH.2", workmanship:"EPH.2",
  "1 john":"1JN.4", "god is love":"1JN.4", "perfect love":"1JN.4",
};

// ─────────────────────────────────────────────────────────────────────────────
// THEMES — 5 sensory-safe options
// ─────────────────────────────────────────────────────────────────────────────
const THEMES = {
  cream: { name:"Soft Cream", bg:"#FAF7F2", surface:"#F2EDE4", card:"#FFFFFF", text:"#3D3530", muted:"#8B7D74", accent:"#B8694A", accentBg:"#F5E6DC", border:"#E8DDD4", nav:"#F5F0E8" },
  dusk:  { name:"Dusk Gray",  bg:"#26262A", surface:"#2E2E33", card:"#36363C", text:"#E4E0DB", muted:"#9A9590", accent:"#C4956A", accentBg:"#3E3020", border:"#44444A", nav:"#2A2A2F" },
  blue:  { name:"Muted Blue", bg:"#EEF3F8", surface:"#E2EDF6", card:"#FFFFFF", text:"#2C3E50", muted:"#6B85A0", accent:"#4A7FA8", accentBg:"#D0E4F2", border:"#C4D8EC", nav:"#E6F0F8" },
  warm:  { name:"Warm Amber", bg:"#FBF4E8", surface:"#F5ECD8", card:"#FFFAF2", text:"#3A2E20", muted:"#8A7260", accent:"#A87840", accentBg:"#EDD9B0", border:"#E4D4B8", nav:"#F0E4CC" },
  dyslexia: { name:"Dyslexia-Friendly", bg:"#FFFDE7", surface:"#FFF9C4", card:"#FFFFF0", text:"#1A1A1A", muted:"#555550", accent:"#1A5296", accentBg:"#D4E6FF", border:"#D0C870", nav:"#FFF8A0" },
};

// ─────────────────────────────────────────────────────────────────────────────
// LOCAL STORAGE
// ─────────────────────────────────────────────────────────────────────────────
const LS = {
  get:(k,d=null)=>{ try{ const v=localStorage.getItem(k); return v?JSON.parse(v):d; }catch{return d;} },
  set:(k,v)=>{ try{ localStorage.setItem(k,JSON.stringify(v)); }catch{} },
};

// ─────────────────────────────────────────────────────────────────────────────
// MAIN APP
// ─────────────────────────────────────────────────────────────────────────────
export default function SanctuaryApp() {
  // ── Persisted Preferences
  const [themeName, setThemeName] = useState(()=>LS.get("snc_theme","cream"));
  const [fontSize, setFontSize]   = useState(()=>LS.get("snc_fs",17));
  const [dyslexiaFont, setDyslexiaFont] = useState(()=>LS.get("snc_dfont",false));
  const [highContrast, setHighContrast] = useState(()=>LS.get("snc_hc",false));
  const [rulerOn, setRulerOn]     = useState(()=>LS.get("snc_ruler",false));

  // ── Persisted User Data
  const [bookmarks,    setBookmarks]    = useState(()=>LS.get("snc_bkm",[]));
  const [highlights,   setHighlights]   = useState(()=>LS.get("snc_hl",{}));
  const [notes,        setNotes]        = useState(()=>LS.get("snc_notes",{}));
  const [prayers,      setPrayers]      = useState(()=>LS.get("snc_prayers",[]));
  const [lastRead,     setLastRead]     = useState(()=>LS.get("snc_last",{ref:"PSA.23",book:"PSA",ch:23}));
  const [history,      setHistory]      = useState(()=>LS.get("snc_hist",[]));

  // ── UI State
  const [page,       setPage]       = useState("home");
  const [readMode,   setReadMode]   = useState("normal");
  const [curRef,     setCurRef]     = useState(lastRead?.ref||"PSA.23");
  const [curBook,    setCurBook]    = useState(lastRead?.book||"PSA");
  const [curCh,      setCurCh]      = useState(lastRead?.ch||23);
  const [focusIdx,   setFocusIdx]   = useState(0);
  const [rulerY,     setRulerY]     = useState(220);
  const [query,      setQuery]      = useState("");
  const [results,    setResults]    = useState(null);
  const [showBooks,  setShowBooks]  = useState(false);
  const [showChs,    setShowChs]    = useState(false);
  const [showRefl,   setShowRefl]   = useState(false);
  const [savedTab,   setSavedTab]   = useState("bookmarks");
  const [prayerDraft,setPrayerDraft]= useState("");
  const [toast,      setToast]      = useState(null);

  // ── Derived
  const theme = useMemo(()=>{
    const t = THEMES[themeName]||THEMES.cream;
    if(highContrast) return {...t, text: themeName==="dusk"?"#FFFFFF":"#000000", muted: themeName==="dusk"?"#DDDDDD":"#2A2A2A"};
    return t;
  },[themeName,highContrast]);
  const bodyFont = dyslexiaFont?"'OpenDyslexic','Comic Sans MS',Georgia,serif":"'Lora',Georgia,serif";
  const uiFont   = "'Nunito','Quicksand',system-ui,sans-serif";
  const chapterData = CHAPTERS[curRef]||null;
  const bookMeta    = BIBLE_BOOKS.find(b=>b.id===curBook);
  const isBookmarked = bookmarks.includes(curRef);
  const weekDays = useMemo(()=>{
    const s=new Set(); const now=new Date();
    history.forEach(e=>{ const d=new Date(e.date); if((now-d)/(864e5)<7) s.add(e.date); });
    return s.size;
  },[history]);

  // ── Persist
  useEffect(()=>LS.set("snc_theme",themeName),[themeName]);
  useEffect(()=>LS.set("snc_fs",fontSize),[fontSize]);
  useEffect(()=>LS.set("snc_dfont",dyslexiaFont),[dyslexiaFont]);
  useEffect(()=>LS.set("snc_hc",highContrast),[highContrast]);
  useEffect(()=>LS.set("snc_ruler",rulerOn),[rulerOn]);
  useEffect(()=>LS.set("snc_bkm",bookmarks),[bookmarks]);
  useEffect(()=>LS.set("snc_notes",notes),[notes]);
  useEffect(()=>LS.set("snc_prayers",prayers),[prayers]);
  useEffect(()=>LS.set("snc_last",lastRead),[lastRead]);
  useEffect(()=>LS.set("snc_hist",history),[history]);

  const showToast = (msg)=>{ setToast(msg); setTimeout(()=>setToast(null),2400); };

  const goRead = useCallback((ref,book,ch)=>{
    setCurRef(ref); setCurBook(book); setCurCh(ch);
    setFocusIdx(0); setShowRefl(false);
    setLastRead({ref,book,ch});
    const today = new Date().toDateString();
    setHistory(h=>[{ref,book,ch,date:today},...h.filter(e=>!(e.ref===ref&&e.date===today))].slice(0,60));
    setPage("read");
    window.scrollTo(0,0);
  },[]);

  const toggleBookmark = ()=>{
    setBookmarks(b=> isBookmarked ? (showToast("Bookmark removed"),b.filter(x=>x!==curRef)) : (showToast("Saved to bookmarks ✓"),[...b,curRef]));
  };

  const search = ()=>{
    if(!query.trim()) return;
    const q = query.toLowerCase().trim();
    const res=[];
    // Reference e.g. "john 3" or "psalm 23"
    const rm = q.match(/^(\d?\s*[a-z]+)\s*(\d+)$/i);
    if(rm){
      const bn=rm[1].trim().toLowerCase(), ch=parseInt(rm[2]);
      const found=BIBLE_BOOKS.find(b=>b.name.toLowerCase().startsWith(bn)||b.id.toLowerCase()===bn);
      if(found&&ch>=1&&ch<=found.ch){ res.push({ref:`${found.id}.${ch}`,display:`${found.name} ${ch}`,type:"ref"}); }
    }
    // Keyword
    for(const [kw,ref] of Object.entries(KEYWORDS)){
      if(q.includes(kw)&&!res.find(r=>r.ref===ref)){
        const d=CHAPTERS[ref]; const [bi,c]=ref.split("."); const bk=BIBLE_BOOKS.find(b=>b.id===bi);
        res.push({ref,display:`${bk?.name} ${c}`,type:"keyword",preview:d?.verses?.[0]?.text?.slice(0,90)+"…"});
      }
    }
    // Book name
    BIBLE_BOOKS.forEach(b=>{ if(b.name.toLowerCase().includes(q)&&!res.find(r=>r.ref?.startsWith(b.id))){
      res.push({ref:`${b.id}.1`,display:`${b.name} (chapter 1)`,type:"book"});
    }});
    setResults(res);
  };

  // ── Style helpers
  const T = theme;
  const card = { background:T.card, borderRadius:"16px", padding:"16px", border:`1px solid ${T.border}`, boxShadow:"0 2px 8px rgba(0,0,0,0.04)" };
  const btn = (v="primary")=>({
    background: v==="primary"?T.accent:v==="ghost"?"transparent":T.surface,
    color: v==="primary"?"#fff":T.text,
    border: v==="outline"?`1.5px solid ${T.border}`:"none",
    borderRadius:"12px", padding:"11px 18px",
    fontFamily:uiFont, fontSize:"15px", cursor:"pointer", fontWeight:600,
    transition:"opacity 0.15s, transform 0.1s", lineHeight:1.3,
    WebkitTapHighlightColor:"transparent",
  });
  const pill = (active=false)=>({
    background: active?T.accentBg:T.surface, color: active?T.accent:T.muted,
    border:`1.5px solid ${active?T.accent:T.border}`,
    borderRadius:"20px", padding:"7px 15px",
    fontFamily:uiFont, fontSize:"13px", cursor:"pointer", fontWeight:600,
    transition:"all 0.15s", whiteSpace:"nowrap",
  });

  // ── HOME PAGE
  const HomePage = ()=>(
    <div style={{padding:"28px 16px 8px"}}>
      <div style={{display:"flex",alignItems:"flex-start",justifyContent:"space-between",marginBottom:"24px"}}>
        <div>
          <h1 style={{margin:0,fontSize:"28px",fontFamily:"'Lora',Georgia,serif",fontWeight:700,color:T.text,letterSpacing:"-0.3px"}}>Sanctuary</h1>
          <p style={{margin:"3px 0 0",fontSize:"14px",color:T.muted}}>A quiet place for Scripture</p>
        </div>
        <span style={{fontSize:"30px",marginTop:"2px"}}>🕊️</span>
      </div>

      {/* Gentle welcome card */}
      <div style={{...card,background:T.accentBg,border:`1px solid ${T.accent}30`,marginBottom:"18px"}}>
        <p style={{margin:0,fontSize:"15px",color:T.text,lineHeight:1.65,fontFamily:bodyFont}}>
          {history.length===0
            ? "Welcome. There's no rush here. Open whatever feels right today. 🌿"
            : weekDays===0
              ? "Welcome back. Whenever you're ready, your place is here. 🌿"
              : weekDays===1
                ? "You opened the Bible this week — that's something. Keep going at your own pace. 🌱"
                : `You've read on ${weekDays} days this week. Every moment here matters. 🌱`}
        </p>
      </div>

      {/* Continue reading */}
      {lastRead && (
        <div style={{marginBottom:"18px"}}>
          <SectionLabel label="Pick up where you left off" T={T} uiFont={uiFont} />
          <button style={{...card,width:"100%",textAlign:"left",cursor:"pointer",border:`1.5px solid ${T.accent}40`,display:"block",background:T.card,padding:"14px 16px"}}
            onClick={()=>goRead(lastRead.ref,lastRead.book,lastRead.ch)}>
            <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
              <div>
                <p style={{margin:0,fontWeight:700,fontSize:"17px",color:T.text,fontFamily:bodyFont}}>
                  {BIBLE_BOOKS.find(b=>b.id===lastRead.book)?.name} {lastRead.ch}
                </p>
                <p style={{margin:"3px 0 0",fontSize:"13px",color:T.muted}}>Continue reading →</p>
              </div>
              <span style={{fontSize:"24px"}}>📌</span>
            </div>
          </button>
        </div>
      )}

      {/* Quick start */}
      <SectionLabel label="Good places to start" T={T} uiFont={uiFont} />
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:"10px",marginBottom:"20px"}}>
        {[
          {ref:"PSA.23",book:"PSA",ch:23,label:"Psalm 23",sub:"Comfort & care",emoji:"🌿"},
          {ref:"PHP.4",book:"PHP",ch:4,label:"Philippians 4",sub:"Peace & strength",emoji:"✨"},
          {ref:"MAT.11",book:"MAT",ch:11,label:"Matthew 11",sub:"Rest for the weary",emoji:"🕊️"},
          {ref:"ROM.8",book:"ROM",ch:8,label:"Romans 8",sub:"Loved, no matter what",emoji:"🌅"},
          {ref:"PSA.139",book:"PSA",ch:139,label:"Psalm 139",sub:"You are known & loved",emoji:"💛"},
          {ref:"ISA.40",book:"ISA",ch:40,label:"Isaiah 40",sub:"Renewed strength",emoji:"🦅"},
        ].map(item=>(
          <button key={item.ref} style={{...card,cursor:"pointer",textAlign:"left",border:`1px solid ${T.border}`,padding:"14px 14px"}}
            onClick={()=>goRead(item.ref,item.book,item.ch)}>
            <div style={{fontSize:"22px",marginBottom:"6px"}}>{item.emoji}</div>
            <p style={{margin:0,fontWeight:700,fontSize:"14px",color:T.text,fontFamily:bodyFont}}>{item.label}</p>
            <p style={{margin:"3px 0 0",fontSize:"12px",color:T.muted}}>{item.sub}</p>
          </button>
        ))}
      </div>

      {/* I Need… */}
      <SectionLabel label="I need…" T={T} uiFont={uiFont} />
      <div style={{display:"flex",flexWrap:"wrap",gap:"8px",marginBottom:"8px"}}>
        {EMOTIONS.slice(0,8).map(e=>(
          <button key={e.id} style={{background:e.color+"25",border:`1.5px solid ${e.color}50`,borderRadius:"20px",padding:"8px 14px",cursor:"pointer",fontSize:"14px",color:T.text,fontFamily:uiFont,fontWeight:600}}
            onClick={()=>setPage("emotions")}>{e.emoji} {e.label}</button>
        ))}
        <button style={pill(false)} onClick={()=>setPage("emotions")}>See all →</button>
      </div>
    </div>
  );

  // ── READ PAGE
  const ReadPage = ()=>{
    const data = chapterData;
    const verses = data?.verses||[];
    // Group into paragraphs of ~2 verses for focus mode
    const paragraphs = useMemo(()=>{
      const ps=[]; let p=[];
      verses.forEach((v,i)=>{ p.push(v); if(p.length>=2||i===verses.length-1){ps.push([...p]);p=[];} });
      return ps;
    },[verses]);

    return (
      <div>
        {/* Sticky top bar */}
        <div style={{background:T.nav,borderBottom:`1px solid ${T.border}`,padding:"10px 14px",display:"flex",alignItems:"center",gap:"6px",position:"sticky",top:0,zIndex:50,backdropFilter:"blur(8px)"}}>
          <button style={{background:"none",border:"none",cursor:"pointer",padding:"6px 10px 6px 0",display:"flex",alignItems:"center",gap:"4px"}}
            onClick={()=>setShowBooks(true)}>
            <span style={{fontWeight:700,color:T.text,fontSize:"17px",fontFamily:bodyFont}}>{bookMeta?.name} {curCh}</span>
            <span style={{color:T.muted,fontSize:"14px"}}>▾</span>
          </button>
          <div style={{flex:1}}/>
          <IconBtn icon={isBookmarked?"🔖":"🏷️"} label="Bookmark" onClick={toggleBookmark} T={T}/>
          <IconBtn icon="📏" label="Ruler" onClick={()=>setRulerOn(r=>!r)} active={rulerOn} T={T}/>
        </div>

        {/* Mode tabs */}
        <div style={{display:"flex",gap:"6px",padding:"10px 14px",overflowX:"auto",borderBottom:`1px solid ${T.border}`}}>
          {[["normal","Normal"],["focus","One at a time"],["study","Study"],["summary","Summary"]].map(([m,l])=>(
            <button key={m} style={pill(readMode===m)} onClick={()=>{setReadMode(m);setFocusIdx(0);setShowRefl(false);}}>{l}</button>
          ))}
        </div>

        {/* Reading ruler */}
        {rulerOn&&(
          <div style={{padding:"4px 14px 0",background:T.surface}}>
            <input type="range" min={60} max={700} value={rulerY} onChange={e=>setRulerY(+e.target.value)}
              style={{width:"100%",accentColor:T.accent}}/>
          </div>
        )}
        {rulerOn&&<div style={{position:"fixed",top:rulerY,left:0,right:0,height:"36px",background:T.accent+"18",borderTop:`2px solid ${T.accent}40`,borderBottom:`2px solid ${T.accent}40`,zIndex:45,pointerEvents:"none"}}/>}

        {/* Summary mode */}
        {readMode==="summary"&&(
          <div style={{padding:"16px"}}>
            {data?(
              <>
                <div style={{...card,background:T.accentBg,marginBottom:"12px"}}>
                  <Label text="Chapter Summary" T={T} accent/>
                  <p style={{margin:0,lineHeight:1.75,fontFamily:bodyFont,fontSize:fontSize+"px",color:T.text}}>{data.summary}</p>
                </div>
                <div style={{...card,marginBottom:"12px"}}>
                  <Label text="In plain English" T={T} accent/>
                  <p style={{margin:0,lineHeight:1.75,fontFamily:bodyFont,fontSize:fontSize+"px",color:T.text}}>{data.plainEnglish}</p>
                </div>
                {data.pronunciations&&(
                  <div style={{...card,marginBottom:"12px"}}>
                    <Label text="Pronunciation help" T={T} accent/>
                    {data.pronunciations.map((p,i)=>(
                      <div key={i} style={{marginBottom:"6px"}}>
                        <span style={{fontWeight:700,color:T.text}}>{p.word}</span>
                        <span style={{color:T.muted}}> → </span>
                        <span style={{color:T.accent,fontFamily:bodyFont}}>{p.say}</span>
                        {p.meaning&&<span style={{color:T.muted,fontSize:"13px"}}> — {p.meaning}</span>}
                      </div>
                    ))}
                  </div>
                )}
                <button style={{...btn("primary"),width:"100%"}} onClick={()=>setReadMode("normal")}>Read the passage →</button>
              </>
            ):<NoData bk={bookMeta} ch={curCh} T={T} card={card} uiFont={uiFont}/>}
          </div>
        )}

        {/* Focus mode — one paragraph at a time */}
        {readMode==="focus"&&(
          <div style={{padding:"16px"}}>
            {data?.summary&&(
              <div style={{...card,background:T.accentBg,marginBottom:"14px",fontSize:"14px",color:T.text,lineHeight:1.6,fontFamily:bodyFont}}>
                {data.summary}
              </div>
            )}
            {!data&&<NoData bk={bookMeta} ch={curCh} T={T} card={card} uiFont={uiFont}/>}
            {paragraphs[focusIdx]&&(
              <div style={{...card,minHeight:"160px"}}>
                {paragraphs[focusIdx].map(v=>(
                  <p key={v.v} style={{margin:"0 0 14px",lineHeight:1.9,fontFamily:bodyFont,fontSize:fontSize+"px",color:T.text}}>
                    <span style={{color:T.accent,fontWeight:700,fontSize:"12px",marginRight:"8px"}}>{v.v}</span>
                    {v.text}
                  </p>
                ))}
              </div>
            )}
            {paragraphs.length>0&&(
              <div style={{display:"flex",alignItems:"center",gap:"10px",marginTop:"14px"}}>
                <button style={{...btn("outline"),flex:1}} disabled={focusIdx===0} onClick={()=>setFocusIdx(i=>i-1)}>← Back</button>
                <span style={{color:T.muted,fontSize:"13px",whiteSpace:"nowrap",textAlign:"center",minWidth:"60px"}}>
                  {focusIdx+1} / {paragraphs.length}
                </span>
                {focusIdx<paragraphs.length-1
                  ?<button style={{...btn("primary"),flex:1}} onClick={()=>setFocusIdx(i=>i+1)}>Next →</button>
                  :<button style={{...btn("primary"),flex:1}} onClick={()=>setShowRefl(true)}>Finish ✓</button>
                }
              </div>
            )}
            {showRefl&&data?.reflection&&(
              <div style={{...card,background:T.accentBg,marginTop:"14px",border:`1px solid ${T.accent}35`}}>
                <Label text="A gentle reflection" T={T} accent/>
                <p style={{margin:0,fontFamily:bodyFont,lineHeight:1.75,fontSize:fontSize+"px",color:T.text}}>{data.reflection}</p>
              </div>
            )}
          </div>
        )}

        {/* Normal / Study mode */}
        {(readMode==="normal"||readMode==="study")&&(
          <div style={{padding:"16px"}}>
            {data?.summary&&(
              <div style={{...card,background:T.accentBg,marginBottom:"14px",border:`1px solid ${T.accent}25`}}>
                <Label text="About this passage" T={T} accent/>
                <p style={{margin:0,fontSize:"14px",lineHeight:1.65,color:T.text,fontFamily:bodyFont}}>{data.summary}</p>
              </div>
            )}
            {data?(
              <div style={{...card}}>
                {data.verses.map(v=>(
                  <p key={v.v} style={{margin:"0 0 16px",lineHeight:1.9,fontFamily:bodyFont,fontSize:fontSize+"px",color:T.text}}>
                    <span style={{color:T.accent,fontWeight:700,fontSize:"11px",marginRight:"8px",verticalAlign:"1px"}}>{v.v}</span>
                    {v.text}
                  </p>
                ))}
              </div>
            ):<NoData bk={bookMeta} ch={curCh} T={T} card={card} uiFont={uiFont}/>}

            {/* Study extras */}
            {readMode==="study"&&data&&(
              <>
                <div style={{...card,marginTop:"12px"}}>
                  <Label text="Plain English explanation" T={T} accent/>
                  <p style={{margin:0,lineHeight:1.75,fontSize:fontSize+"px",fontFamily:bodyFont,color:T.text}}>{data.plainEnglish}</p>
                </div>
                {data.crossRefs&&(
                  <div style={{...card,marginTop:"10px"}}>
                    <Label text="Cross references" T={T} accent/>
                    <div style={{display:"flex",flexWrap:"wrap",gap:"6px"}}>
                      {data.crossRefs.map((cr,i)=>(
                        <span key={i} style={{background:T.accentBg,color:T.accent,borderRadius:"8px",padding:"5px 11px",fontSize:"13px",fontFamily:uiFont,fontWeight:600}}>{cr}</span>
                      ))}
                    </div>
                  </div>
                )}
                {data.pronunciations&&(
                  <div style={{...card,marginTop:"10px"}}>
                    <Label text="Pronunciation help" T={T} accent/>
                    {data.pronunciations.map((p,i)=>(
                      <p key={i} style={{margin:"0 0 6px",fontSize:"14px",color:T.text}}>
                        <span style={{fontWeight:700}}>{p.word}</span> → <span style={{color:T.accent,fontFamily:bodyFont}}>{p.say}</span>
                        {p.meaning&&<span style={{color:T.muted}}> ({p.meaning})</span>}
                      </p>
                    ))}
                  </div>
                )}
                <div style={{...card,marginTop:"10px"}}>
                  <Label text="Private note" T={T} accent/>
                  <textarea value={notes[curRef]||""} onChange={e=>setNotes(n=>({...n,[curRef]:e.target.value}))}
                    placeholder="Write a thought, question, or anything you want to remember…"
                    style={{width:"100%",background:T.surface,border:`1.5px solid ${T.border}`,borderRadius:"10px",padding:"10px 12px",fontFamily:bodyFont,fontSize:"15px",color:T.text,outline:"none",minHeight:"90px",resize:"vertical",boxSizing:"border-box"}}/>
                </div>
              </>
            )}

            {/* Reflection */}
            {data?.reflection&&(showRefl||readMode==="study")&&(
              <div style={{...card,background:T.accentBg,marginTop:"12px",border:`1px solid ${T.accent}35`}}>
                <Label text="A gentle reflection" T={T} accent/>
                <p style={{margin:0,fontFamily:bodyFont,lineHeight:1.75,fontSize:fontSize+"px",color:T.text}}>{data.reflection}</p>
              </div>
            )}
            {data?.reflection&&!showRefl&&readMode==="normal"&&(
              <button style={{...btn("outline"),marginTop:"12px",width:"100%"}} onClick={()=>setShowRefl(true)}>
                Reflection prompt (optional)
              </button>
            )}

            {/* Chapter navigation */}
            <div style={{display:"flex",gap:"10px",marginTop:"18px"}}>
              {curCh>1&&<button style={{...btn("outline"),flex:1}} onClick={()=>{const c=curCh-1;goRead(`${curBook}.${c}`,curBook,c);}}>← Previous</button>}
              {bookMeta&&curCh<bookMeta.ch&&<button style={{...btn("primary"),flex:1}} onClick={()=>{const c=curCh+1;goRead(`${curBook}.${c}`,curBook,c);}}>Next chapter →</button>}
            </div>
          </div>
        )}
      </div>
    );
  };

  // ── SEARCH PAGE
  const SearchPage = ()=>(
    <div style={{padding:"24px 16px"}}>
      <h2 style={{margin:"0 0 4px",fontFamily:"'Lora',Georgia,serif",fontSize:"22px",color:T.text}}>Search</h2>
      <p style={{margin:"0 0 16px",color:T.muted,fontSize:"14px"}}>Find scripture by reference, keyword, or how you're feeling</p>
      <div style={{display:"flex",gap:"8px",marginBottom:"12px"}}>
        <input value={query} onChange={e=>setQuery(e.target.value)} onKeyDown={e=>e.key==="Enter"&&search()}
          placeholder="e.g. Psalm 23, anxiety, peace, rest, strength…"
          style={{flex:1,background:T.surface,border:`1.5px solid ${T.border}`,borderRadius:"12px",padding:"12px 14px",fontFamily:uiFont,fontSize:"16px",color:T.text,outline:"none"}}/>
        <button style={btn("primary")} onClick={search}>Go</button>
      </div>
      <div style={{display:"flex",flexWrap:"wrap",gap:"6px",marginBottom:"18px"}}>
        {["anxiety","rest","strength","peace","love","fear","hope","forgiveness"].map(kw=>(
          <button key={kw} style={pill(false)} onClick={()=>{setQuery(kw);setTimeout(search,50);}}>{kw}</button>
        ))}
      </div>
      {results===null&&(
        <div style={{...card,textAlign:"center",padding:"36px 16px",color:T.muted,fontSize:"14px",lineHeight:1.6}}>
          Type something above and tap Go — or try one of the suggestions<br/>
          <button style={{...btn("outline"),marginTop:"12px"}} onClick={()=>setPage("emotions")}>Browse by feeling →</button>
        </div>
      )}
      {results?.length===0&&(
        <div style={{...card,textAlign:"center",padding:"36px 16px",color:T.muted,fontSize:"14px",lineHeight:1.6}}>
          Nothing found for that. Try a different word, or browse by emotion.<br/>
          <button style={{...btn("outline"),marginTop:"12px"}} onClick={()=>setPage("emotions")}>Browse by feeling →</button>
        </div>
      )}
      {results?.map((r,i)=>{
        const [bi,c]=r.ref.split(".");
        return(
          <button key={i} style={{...card,display:"block",width:"100%",textAlign:"left",cursor:"pointer",marginBottom:"9px"}}
            onClick={()=>goRead(r.ref,bi,parseInt(c))}>
            <p style={{margin:0,fontWeight:700,fontSize:"15px",color:T.text,fontFamily:bodyFont}}>{r.display}</p>
            {r.preview&&<p style={{margin:"5px 0 0",fontSize:"13px",color:T.muted,lineHeight:1.5}}>{r.preview}</p>}
          </button>
        );
      })}
    </div>
  );

  // ── EMOTIONS PAGE
  const EmotionsPage = ()=>(
    <div style={{padding:"24px 16px"}}>
      <h2 style={{margin:"0 0 4px",fontFamily:"'Lora',Georgia,serif",fontSize:"22px",color:T.text}}>I need…</h2>
      <p style={{margin:"0 0 18px",color:T.muted,fontSize:"14px"}}>Find scripture for wherever you are right now</p>
      <div style={{display:"flex",flexDirection:"column",gap:"10px"}}>
        {EMOTIONS.map(cat=><EmotionCard key={cat.id} cat={cat} T={T} card={card} pill={pill} goRead={goRead} bodyFont={bodyFont} fontSize={fontSize} uiFont={uiFont}/>)}
      </div>
    </div>
  );

  // ── SAVED PAGE
  const SavedPage = ()=>(
    <div style={{padding:"24px 16px"}}>
      <h2 style={{margin:"0 0 16px",fontFamily:"'Lora',Georgia,serif",fontSize:"22px",color:T.text}}>Saved</h2>
      <div style={{display:"flex",gap:"8px",marginBottom:"18px",overflowX:"auto"}}>
        {[["bookmarks","Bookmarks"],["notes","Notes"],["prayers","Prayers"]].map(([id,l])=>(
          <button key={id} style={pill(savedTab===id)} onClick={()=>setSavedTab(id)}>{l}</button>
        ))}
      </div>
      {savedTab==="bookmarks"&&(
        bookmarks.length===0
          ?<Empty icon="🔖" msg="No bookmarks yet. Tap the tag icon while reading to save a passage." card={card} T={T} uiFont={uiFont}/>
          :bookmarks.map(ref=>{
            const[bi,c]=ref.split("."); const bk=BIBLE_BOOKS.find(b=>b.id===bi);
            return(
              <button key={ref} style={{...card,display:"block",width:"100%",textAlign:"left",cursor:"pointer",marginBottom:"9px"}}
                onClick={()=>goRead(ref,bi,parseInt(c))}>
                <p style={{margin:0,fontWeight:700,color:T.text,fontFamily:bodyFont}}>{bk?.name} {c}</p>
                <p style={{margin:"3px 0 0",fontSize:"13px",color:T.muted}}>Tap to read</p>
              </button>
            );
          })
      )}
      {savedTab==="notes"&&(
        Object.keys(notes).filter(k=>notes[k]).length===0
          ?<Empty icon="📝" msg="No notes yet. Switch to Study mode while reading to write private notes." card={card} T={T} uiFont={uiFont}/>
          :Object.entries(notes).filter(([,v])=>v).map(([ref,text])=>{
            const[bi,c]=ref.split("."); const bk=BIBLE_BOOKS.find(b=>b.id===bi);
            return(
              <div key={ref} style={{...card,marginBottom:"10px"}}>
                <p style={{margin:"0 0 8px",fontWeight:700,fontSize:"13px",color:T.accent}}>{bk?.name} {c}</p>
                <p style={{margin:0,fontFamily:bodyFont,lineHeight:1.65,fontSize:fontSize+"px",color:T.text}}>{text}</p>
              </div>
            );
          })
      )}
      {savedTab==="prayers"&&(
        <div>
          <div style={{...card,marginBottom:"12px"}}>
            <Label text="Write a prayer" T={T} accent/>
            <textarea value={prayerDraft} onChange={e=>setPrayerDraft(e.target.value)}
              placeholder="Just write. It doesn't have to be perfect…"
              style={{width:"100%",background:T.surface,border:`1.5px solid ${T.border}`,borderRadius:"10px",padding:"10px 12px",fontFamily:bodyFont,fontSize:"15px",color:T.text,outline:"none",minHeight:"100px",resize:"vertical",boxSizing:"border-box"}}/>
            <button style={{...btn("primary"),marginTop:"10px"}} onClick={()=>{
              if(!prayerDraft.trim())return;
              setPrayers(p=>[{text:prayerDraft,date:new Date().toLocaleDateString()},...p]);
              setPrayerDraft(""); showToast("Prayer saved 🕊️");
            }}>Save prayer</button>
          </div>
          {prayers.length===0
            ?<Empty icon="🕊️" msg="Your private prayers will appear here. Nothing is shared or stored online." card={card} T={T} uiFont={uiFont}/>
            :prayers.map((p,i)=>(
              <div key={i} style={{...card,marginBottom:"10px"}}>
                <p style={{margin:"0 0 6px",fontSize:"12px",color:T.muted}}>{p.date}</p>
                <p style={{margin:0,fontFamily:bodyFont,lineHeight:1.65,color:T.text}}>{p.text}</p>
              </div>
            ))
          }
        </div>
      )}
    </div>
  );

  // ── SETTINGS PAGE
  const SettingsPage = ()=>(
    <div style={{padding:"24px 16px"}}>
      <h2 style={{margin:"0 0 4px",fontFamily:"'Lora',Georgia,serif",fontSize:"22px",color:T.text}}>Settings</h2>
      <p style={{margin:"0 0 20px",color:T.muted,fontSize:"14px"}}>Adjust Sanctuary to feel right for you</p>

      <div style={{...card,marginBottom:"12px"}}>
        <Label text="Text size" T={T}/>
        <div style={{display:"flex",alignItems:"center",gap:"12px",marginTop:"4px"}}>
          <button style={{...btn("outline"),padding:"8px 16px",fontSize:"18px",fontWeight:700}} onClick={()=>setFontSize(f=>Math.max(13,f-1))}>A−</button>
          <span style={{flex:1,textAlign:"center",fontFamily:bodyFont,fontSize:fontSize+"px",color:T.text,lineHeight:1.4}}>Sample — {fontSize}px</span>
          <button style={{...btn("outline"),padding:"8px 16px",fontSize:"18px",fontWeight:700}} onClick={()=>setFontSize(f=>Math.min(26,f+1))}>A+</button>
        </div>
      </div>

      <div style={{...card,marginBottom:"12px"}}>
        <Label text="Theme" T={T}/>
        <div style={{display:"flex",flexDirection:"column",gap:"8px",marginTop:"8px"}}>
          {Object.entries(THEMES).map(([k,t])=>(
            <button key={k} style={{...pill(themeName===k),display:"flex",alignItems:"center",gap:"10px",textAlign:"left"}}
              onClick={()=>setThemeName(k)}>
              <span style={{width:"18px",height:"18px",borderRadius:"50%",background:t.bg,border:`2px solid ${t.accent}`,display:"inline-block",flexShrink:0}}/>
              {t.name}
            </button>
          ))}
        </div>
      </div>

      <div style={{...card,marginBottom:"12px"}}>
        <Label text="Accessibility" T={T}/>
        <div style={{display:"flex",flexDirection:"column",gap:"10px",marginTop:"8px"}}>
          <Toggle label="Dyslexia-friendly font" value={dyslexiaFont} onChange={setDyslexiaFont} T={T} uiFont={uiFont}/>
          <Toggle label="Higher contrast text" value={highContrast} onChange={setHighContrast} T={T} uiFont={uiFont}/>
          <Toggle label="Reading ruler" value={rulerOn} onChange={setRulerOn} T={T} uiFont={uiFont}/>
        </div>
      </div>

      <div style={{...card,marginBottom:"12px"}}>
        <Label text="About Sanctuary" T={T}/>
        <p style={{margin:"8px 0 0",fontSize:"13px",color:T.muted,lineHeight:1.65}}>
          Scripture text is from the World English Bible (WEB), a public domain translation. All your notes, prayers, bookmarks, and highlights are stored only on your device — nothing is uploaded, shared, or collected. Sanctuary has no ads, no streaks, no pressure.
        </p>
      </div>
    </div>
  );

  // ── BOOK CHOOSER MODAL
  const BookChooser = ()=>(
    <Modal onClose={()=>setShowBooks(false)} T={T} uiFont={uiFont}>
      <h3 style={{margin:"0 0 16px",fontFamily:"'Lora',Georgia,serif",color:T.text}}>Choose a Book</h3>
      {["OT","NT"].map(t=>(
        <div key={t} style={{marginBottom:"16px"}}>
          <p style={{margin:"0 0 8px",fontSize:"12px",fontWeight:700,color:T.muted,textTransform:"uppercase",letterSpacing:"0.6px"}}>
            {t==="OT"?"Old Testament":"New Testament"}
          </p>
          <div style={{display:"flex",flexWrap:"wrap",gap:"6px"}}>
            {BIBLE_BOOKS.filter(b=>b.t===t).map(b=>(
              <button key={b.id} style={pill(b.id===curBook)} onClick={()=>{setCurBook(b.id);setShowBooks(false);setShowChs(true);}}>
                {b.name}
              </button>
            ))}
          </div>
        </div>
      ))}
    </Modal>
  );

  const ChapterChooser = ()=>{
    const bk=BIBLE_BOOKS.find(b=>b.id===curBook);
    return(
      <Modal onClose={()=>setShowChs(false)} T={T} uiFont={uiFont}>
        <h3 style={{margin:"0 0 16px",fontFamily:"'Lora',Georgia,serif",color:T.text}}>{bk?.name}</h3>
        <div style={{display:"flex",flexWrap:"wrap",gap:"8px"}}>
          {Array.from({length:bk?.ch||0},(_,i)=>i+1).map(c=>(
            <button key={c} style={{...pill(c===curCh),minWidth:"44px",justifyContent:"center",textAlign:"center"}}
              onClick={()=>{goRead(`${curBook}.${c}`,curBook,c);setShowChs(false);}}>
              {c}
            </button>
          ))}
        </div>
      </Modal>
    );
  };

  // ── RENDER
  return(
    <div style={{minHeight:"100vh",background:T.bg,color:T.text,fontFamily:uiFont,fontSize:fontSize+"px",transition:"background 0.3s,color 0.3s",paddingBottom:"80px"}}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=Nunito:wght@400;600;700&display=swap');
        *{box-sizing:border-box;}body{margin:0;}button{cursor:pointer;-webkit-tap-highlight-color:transparent;}
        textarea,input{color:inherit;}
        ::-webkit-scrollbar{width:4px;height:4px;}::-webkit-scrollbar-thumb{background:rgba(0,0,0,0.12);border-radius:2px;}
        @keyframes fadeUp{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}
        @keyframes slideUp{from{transform:translateY(100%)}to{transform:translateY(0)}}
      `}</style>

      {page==="home"&&<HomePage/>}
      {page==="read"&&<ReadPage/>}
      {page==="search"&&<SearchPage/>}
      {page==="emotions"&&<EmotionsPage/>}
      {page==="saved"&&<SavedPage/>}
      {page==="settings"&&<SettingsPage/>}

      {showBooks&&<BookChooser/>}
      {showChs&&<ChapterChooser/>}

      {/* Toast */}
      {toast&&(
        <div style={{position:"fixed",bottom:"90px",left:"50%",transform:"translateX(-50%)",background:T.text,color:T.bg,borderRadius:"22px",padding:"10px 22px",fontSize:"14px",zIndex:300,boxShadow:"0 4px 20px rgba(0,0,0,0.22)",whiteSpace:"nowrap",fontFamily:uiFont,fontWeight:600,animation:"fadeUp 0.2s ease"}}>
          {toast}
        </div>
      )}

      {/* Bottom Navigation */}
      <nav style={{position:"fixed",bottom:0,left:0,right:0,background:T.nav,borderTop:`1px solid ${T.border}`,display:"flex",justifyContent:"space-around",padding:"8px 0 12px",zIndex:100,backdropFilter:"blur(10px)"}}>
        {[
          ["home","🏠","Home"],
          ["read","📖","Read"],
          ["search","🔍","Search"],
          ["emotions","🌿","I Need"],
          ["saved","🔖","Saved"],
          ["settings","⚙️","Settings"],
        ].map(([p,icon,label])=>(
          <button key={p} onClick={()=>setPage(p)} style={{display:"flex",flexDirection:"column",alignItems:"center",gap:"2px",background:"none",border:"none",cursor:"pointer",color:page===p?T.accent:T.muted,fontSize:"11px",fontFamily:uiFont,padding:"4px 10px",borderRadius:"10px",transition:"color 0.2s",WebkitTapHighlightColor:"transparent"}}>
            <span style={{fontSize:"22px",lineHeight:1,transition:"transform 0.15s",transform:page===p?"scale(1.12)":"scale(1)"}}>{icon}</span>
            <span style={{fontWeight:page===p?700:400}}>{label}</span>
          </button>
        ))}
      </nav>
    </div>
  );
}

// ─────────────────────────────────────────────────────────────────────────────
// UTILITY COMPONENTS
// ─────────────────────────────────────────────────────────────────────────────

function EmotionCard({cat,T,card,pill,goRead,bodyFont,fontSize,uiFont}){
  const [open,setOpen]=useState(false);
  return(
    <div style={{...card,border:`1px solid ${cat.color}50`,overflow:"hidden"}}>
      <button style={{background:"none",border:"none",cursor:"pointer",width:"100%",textAlign:"left",padding:0,WebkitTapHighlightColor:"transparent"}}
        onClick={()=>setOpen(o=>!o)}>
        <div style={{display:"flex",alignItems:"center",justifyContent:"space-between"}}>
          <div style={{display:"flex",alignItems:"center",gap:"12px"}}>
            <span style={{fontSize:"26px",width:"36px",textAlign:"center"}}>{cat.emoji}</span>
            <div>
              <p style={{margin:0,fontWeight:700,fontSize:"16px",color:T.text}}>{cat.label}</p>
              <p style={{margin:"2px 0 0",fontSize:"13px",color:T.muted}}>{cat.desc}</p>
            </div>
          </div>
          <span style={{color:T.muted,fontSize:"16px",marginLeft:"8px"}}>{open?"▲":"▼"}</span>
        </div>
      </button>
      {open&&(
        <div style={{marginTop:"12px",paddingTop:"12px",borderTop:`1px solid ${T.border}`,animation:"fadeUp 0.2s ease"}}>
          {cat.verses.map((v,i)=>{
            const[bi,c]=v.ref.split(".");
            return(
              <button key={i} style={{display:"block",width:"100%",textAlign:"left",background:T.surface,border:"none",borderRadius:"10px",padding:"10px 12px",marginBottom:"8px",cursor:"pointer",WebkitTapHighlightColor:"transparent"}}
                onClick={()=>goRead(v.ref,bi,parseInt(c))}>
                <p style={{margin:"0 0 3px",fontWeight:700,fontSize:"14px",color:cat.color}}>{v.display}</p>
                <p style={{margin:0,fontSize:"13px",color:T.muted,fontFamily:bodyFont,lineHeight:1.5}}>{v.preview}</p>
              </button>
            );
          })}
        </div>
      )}
    </div>
  );
}

function NoData({bk,ch,T,card,uiFont}){
  return(
    <div style={{...card,textAlign:"center",padding:"36px 16px"}}>
      <p style={{fontSize:"30px",margin:"0 0 10px"}}>📜</p>
      <p style={{margin:"0 0 8px",fontWeight:700,color:T.text,fontSize:"16px"}}>{bk?.name} {ch}</p>
      <p style={{margin:"0 0 6px",fontSize:"14px",color:T.muted,lineHeight:1.65}}>
        Full verse text for this chapter isn't bundled in this preview.
      </p>
      <p style={{margin:0,fontSize:"13px",color:T.muted,lineHeight:1.65}}>
        In the full app, all 66 books load from the public-domain WEB API.<br/>
        The code is structured to drop any translation right in.
      </p>
    </div>
  );
}

function Empty({icon,msg,card,T,uiFont}){
  return(
    <div style={{...card,textAlign:"center",padding:"36px 16px",marginTop:"4px"}}>
      <p style={{fontSize:"30px",margin:"0 0 10px"}}>{icon}</p>
      <p style={{margin:0,fontSize:"14px",color:T.muted,lineHeight:1.65}}>{msg}</p>
    </div>
  );
}

function Label({text,T,accent}){
  return(
    <p style={{margin:"0 0 8px",fontWeight:700,fontSize:"13px",color:accent?T.accent:T.muted,textTransform:"uppercase",letterSpacing:"0.5px",fontFamily:"'Nunito','Quicksand',system-ui,sans-serif"}}>
      {text}
    </p>
  );
}

function SectionLabel({label,T,uiFont}){
  return(
    <p style={{margin:"0 0 9px",fontSize:"12px",color:T.muted,fontWeight:700,textTransform:"uppercase",letterSpacing:"0.5px",fontFamily:uiFont}}>
      {label}
    </p>
  );
}

function IconBtn({icon,label,onClick,active,T}){
  return(
    <button onClick={onClick} title={label} style={{background:active?T.accentBg:"none",border:"none",cursor:"pointer",fontSize:"20px",padding:"6px 8px",borderRadius:"10px",WebkitTapHighlightColor:"transparent",transition:"background 0.15s"}}>
      {icon}
    </button>
  );
}

function Toggle({label,value,onChange,T,uiFont}){
  return(
    <div style={{display:"flex",alignItems:"center",justifyContent:"space-between"}}>
      <span style={{fontSize:"14px",color:T.text,fontFamily:uiFont}}>{label}</span>
      <button onClick={()=>onChange(v=>!v)} style={{width:"46px",height:"26px",borderRadius:"13px",background:value?T.accent:T.border,border:"none",cursor:"pointer",position:"relative",transition:"background 0.2s",flexShrink:0,WebkitTapHighlightColor:"transparent"}}>
        <span style={{position:"absolute",top:"3px",left:value?"22px":"3px",width:"20px",height:"20px",borderRadius:"50%",background:"#fff",transition:"left 0.2s",boxShadow:"0 1px 4px rgba(0,0,0,0.2)"}}/>
      </button>
    </div>
  );
}

function Modal({children,onClose,T,uiFont}){
  return(
    <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.45)",zIndex:200,display:"flex",alignItems:"flex-end"}} onClick={onClose}>
      <div style={{background:T.card,borderRadius:"22px 22px 0 0",padding:"20px 16px 32px",width:"100%",maxHeight:"78vh",overflowY:"auto",animation:"slideUp 0.25s ease"}} onClick={e=>e.stopPropagation()}>
        <div style={{width:"40px",height:"4px",background:T.border,borderRadius:"2px",margin:"0 auto 18px"}}/>
        {children}
      </div>
    </div>
  );
}
