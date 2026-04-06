mport React, { useState, useEffect, useCallback, useRef } from 'react';

import { 

  Volume2, 

  Mic, 

  MicOff, 

  RotateCcw, 

  CheckCircle2, 

  XCircle, 

  ChevronRight, 

  BookOpen, 

  Trophy,

  History,

  Settings,

  ChevronDown,

  ChevronUp,

  Sliders

} from 'lucide-react';



// Wilson High Frequency Words organized by Steps

const WILSON_WORDS = {

  "Step 1": ["the", "a", "and", "is", "his", "of", "to", "was", "for", "as", "has", "with", "you", "he", "be", "we", "she", "me", "by", "my", "do", "one", "all", "are"],

  "Step 2": ["from", "have", "said", "they", "were", "what", "where", "who", "which", "there", "their", "here", "when", "your", "into", "should", "could", "would", "other", "another"],

  "Step 3": ["some", "come", "done", "does", "goes", "been", "only", "won", "son", "water", "word", "work", "world", "write", "right", "through", "walk", "talk"],

  "Step 4": ["together", "against", "again", "thought", "bought", "brought", "fought", "caught", "taught", "father", "mother", "brother", "friend", "please", "very", "every"],

  "Step 5": ["enough", "tough", "rough", "laugh", "picture", "measure", "treasure", "pleasure", "ocean", "sugar", "sure", "school", "answer", "listen"],

  "Step 6": ["mountain", "fountain", "captain", "certain", "curtain", "science", "island", "sign", "design", "straight", "weight", "eight", "neighbor"]

};



const App = () => {

  // App State

  const [currentStep, setCurrentStep] = useState(null);

  const [words, setWords] = useState([]);

  const [currentIndex, setCurrentIndex] = useState(0);

  const [userInput, setUserInput] = useState('');

  const [feedback, setFeedback] = useState(null);

  const [score, setScore] = useState({ correct: 0, total: 0 });

  const [isListening, setIsListening] = useState(false);

  const [sessionHistory, setSessionHistory] = useState([]);

  

  // Voice Settings State

  const [showSettings, setShowSettings] = useState(false);

  const [availableVoices, setAvailableVoices] = useState([]);

  const [selectedVoiceName, setSelectedVoiceName] = useState('');

  const [speechRate, setSpeechRate] = useState(0.7); // Default to slower speed



  // Refs

  const recognitionRef = useRef(null);

  const synth = window.speechSynthesis;



  // Load Voices

  useEffect(() => {

    const loadVoices = () => {

      const voices = synth.getVoices();

      setAvailableVoices(voices);

      if (voices.length > 0 && !selectedVoiceName) {

        // Try to find a nice English voice as default

        const defaultVoice = voices.find(v => v.lang.includes('en-US')) || voices[0];

        setSelectedVoiceName(defaultVoice.name);

      }

    };



    loadVoices();

    if (synth.onvoiceschanged !== undefined) {

      synth.onvoiceschanged = loadVoices;

    }

  }, []);



  // Initialize Speech Recognition

  useEffect(() => {

    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    if (SpeechRecognition) {

      recognitionRef.current = new SpeechRecognition();

      recognitionRef.current.lang = 'en-US';

      recognitionRef.current.onresult = (e) => {

        const transcript = e.results[0][0].transcript.toLowerCase().replace(/[^a-z]/g, '');

        setUserInput(transcript);

        checkAnswer(transcript);

        setIsListening(false);

      };

      recognitionRef.current.onend = () => setIsListening(false);

    }

  }, [currentIndex]);



  const speakWord = useCallback((text) => {

    if (synth.speaking) synth.cancel();

    const utter = new SpeechSynthesisUtterance(text);

    

    // Apply Settings

    utter.rate = speechRate;

    const voice = availableVoices.find(v => v.name === selectedVoiceName);

    if (voice) utter.voice = voice;



    synth.speak(utter);

  }, [speechRate, selectedVoiceName, availableVoices]);



  const selectStep = (step) => {

    setCurrentStep(step);

    const shuffled = [...WILSON_WORDS[step]].sort(() => Math.random() - 0.5);

    setWords(shuffled);

    setCurrentIndex(0);

    setScore({ correct: 0, total: 0 });

    setFeedback(null);

    setUserInput('');

    setTimeout(() => speakWord(shuffled[0]), 500);

  };



  const checkAnswer = (input = userInput) => {

    const target = words[currentIndex].toLowerCase();

    const cleanedInput = input.trim().toLowerCase();



    if (cleanedInput === target) {

      setFeedback({ status: 'correct', message: 'Great job!' });

      setScore(prev => ({ ...prev, correct: prev.correct + 1, total: prev.total + 1 }));

    } else {

      setFeedback({ 

        status: 'incorrect', 

        message: `Not quite. The correct spelling is: ${target.toUpperCase()}.` 

      });

      setScore(prev => ({ ...prev, total: prev.total + 1 }));

    }



    setSessionHistory(prev => [{

      word: target,

      input: cleanedInput,

      correct: cleanedInput === target,

      timestamp: new Date().toLocaleTimeString()

    }, ...prev]);

  };



  const nextWord = () => {

    if (currentIndex < words.length - 1) {

      setCurrentIndex(prev => prev + 1);

      setUserInput('');

      setFeedback(null);

      speakWord(words[currentIndex + 1]);

    } else {

      setFeedback({ status: 'complete', message: "You've finished this step!" });

    }

  };



  const startListening = () => {

    if (recognitionRef.current) {

      setIsListening(true);

      recognitionRef.current.start();

    }

  };



  const resetSession = () => {

    setCurrentStep(null);

    setWords([]);

    setSessionHistory([]);

  };



  if (!currentStep) {

    return (

      <div className="min-h-screen bg-slate-50 p-6 flex flex-col items-center">

        <header className="text-center mb-10 mt-8">

          <h1 className="text-4xl font-bold text-slate-800 flex items-center justify-center gap-3">

            <BookOpen className="text-blue-600 w-10 h-10" />

            Wilson HFW Master

          </h1>

          <p className="text-slate-500 mt-2 font-medium">Practice spelling high frequency words</p>

        </header>



        <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4 w-full max-w-4xl">

          {Object.keys(WILSON_WORDS).map(step => (

            <button

              key={step}

              onClick={() => selectStep(step)}

              className="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:border-blue-400 hover:shadow-md transition-all group text-left"

            >

              <h3 className="text-xl font-bold text-slate-800 group-hover:text-blue-600">{step}</h3>

              <p className="text-sm text-slate-500 mt-1">{WILSON_WORDS[step].length} words</p>

              <div className="mt-4 flex items-center text-blue-600 font-medium">

                Start Practicing <ChevronRight className="w-4 h-4 ml-1" />

              </div>

            </button>

          ))}

        </div>

      </div>

    );

  }



  const currentWord = words[currentIndex];

  const isFinished = feedback?.status === 'complete';



  return (

    <div className="min-h-screen bg-slate-50 p-4 md:p-8">

      <div className="max-w-3xl mx-auto">

        <div className="flex justify-between items-center mb-6">

          <button onClick={resetSession} className="flex items-center text-slate-600 hover:text-slate-800 font-medium bg-white px-4 py-2 rounded-xl shadow-sm border">

            <RotateCcw className="w-4 h-4 mr-2" /> Exit

          </button>

          <div className="flex gap-2">

            <button 

              onClick={() => setShowSettings(!showSettings)}

              className={`p-2 rounded-xl border transition-all ${showSettings ? 'bg-blue-600 text-white border-blue-600' : 'bg-white text-slate-600 border-slate-200'}`}

            >

              <Settings className="w-5 h-5" />

            </button>

            <div className="bg-white px-4 py-2 rounded-full shadow-sm border text-sm font-bold text-blue-700">

              {currentStep} — {currentIndex + 1} / {words.length}

            </div>

          </div>

        </div>



        {/* Voice Settings Panel */}

        {showSettings && (

          <div className="bg-white rounded-2xl shadow-md border border-blue-100 p-6 mb-6 animate-in slide-in-from-top-2 duration-200">

            <div className="flex items-center gap-2 mb-4 text-blue-800 font-bold">

              <Sliders className="w-4 h-4" /> Voice Settings

            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">

              <div>

                <label className="block text-sm font-bold text-slate-500 uppercase mb-2">Reading Speed: {Math.round(speechRate * 100)}%</label>

                <input 

                  type="range" 

                  min="0.2" 

                  max="1.5" 

                  step="0.1" 

                  value={speechRate} 

                  onChange={(e) => setSpeechRate(parseFloat(e.target.value))}

                  className="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-blue-600"

                />

                <div className="flex justify-between mt-1 text-xs text-slate-400">

                  <span>Slow</span>

                  <span>Fast</span>

                </div>

              </div>

              <div>

                <label className="block text-sm font-bold text-slate-500 uppercase mb-2">Select Voice</label>

                <select 

                  value={selectedVoiceName}

                  onChange={(e) => setSelectedVoiceName(e.target.value)}

                  className="w-full p-2 bg-slate-50 border border-slate-200 rounded-lg text-sm outline-none focus:border-blue-400"

                >

                  {availableVoices.map(voice => (

                    <option key={voice.name} value={voice.name}>

                      {voice.name} ({voice.lang})

                    </option>

                  ))}

                </select>

              </div>

            </div>

          </div>

        )}



        <div className="bg-white rounded-3xl shadow-xl p-6 md:p-10 mb-8 text-center border border-slate-100 relative overflow-hidden">

          {!isFinished ? (

            <>

              <div className="mb-6">

                <button 

                  onClick={() => speakWord(currentWord)}

                  className="w-24 h-24 bg-blue-50 text-blue-600 rounded-full flex items-center justify-center hover:bg-blue-100 transition-all mx-auto mb-4 shadow-sm hover:scale-105 active:scale-95"

                >

                  <Volume2 className="w-12 h-12" />

                </button>

                <h2 className="text-lg text-slate-400 font-bold tracking-widest uppercase italic">Click to hear word</h2>

              </div>



              {!feedback ? (

                <div className="space-y-6">

                  <input

                    type="text"

                    value={userInput}

                    onChange={(e) => setUserInput(e.target.value)}

                    onKeyPress={(e) => e.key === 'Enter' && checkAnswer()}

                    placeholder="..."

                    className="w-full text-5xl font-black text-center border-b-4 border-slate-100 focus:border-blue-400 outline-none pb-2 transition-all uppercase tracking-[0.2em] text-slate-700"

                    autoFocus

                  />

                  

                  <div className="flex flex-wrap gap-3 justify-center">

                    <button onClick={() => checkAnswer()} className="bg-blue-600 text-white px-10 py-4 rounded-xl font-bold hover:bg-blue-700 transition-colors shadow-lg text-lg">

                      Check Spelling

                    </button>

                    <button onClick={startListening} disabled={isListening} className={`p-4 rounded-xl border-2 transition-all ${isListening ? 'bg-red-50 border-red-200 text-red-600 animate-pulse shadow-inner' : 'bg-slate-50 border-slate-200 text-slate-600 hover:border-blue-300'}`}>

                      {isListening ? <MicOff className="w-7 h-7" /> : <Mic className="w-7 h-7" />}

                    </button>

                  </div>

                </div>

              ) : (

                <div className={`p-8 rounded-2xl animate-in fade-in zoom-in duration-300 ${

                  feedback.status === 'correct' ? 'bg-green-50 text-green-800' : 'bg-red-50 text-red-800'

                }`}>

                  <div className="flex items-center justify-center mb-4">

                    {feedback.status === 'correct' ? <CheckCircle2 className="w-20 h-20 text-green-500" /> : <XCircle className="w-20 h-20 text-red-500" />}

                  </div>

                  <p className="text-3xl font-black mb-4 tracking-tight uppercase">{feedback.message}</p>

                  <button onClick={nextWord} className="bg-white border-2 px-10 py-3 rounded-2xl font-black text-xl hover:shadow-xl transition-all inline-flex items-center">

                    NEXT WORD <ChevronRight className="ml-2 w-7 h-7" />

                  </button>

                </div>

              )}

            </>

          ) : (

            <div className="py-10">

              <Trophy className="w-24 h-24 text-yellow-400 mx-auto mb-6 animate-bounce" />

              <h2 className="text-4xl font-black text-slate-800 mb-2">Step Complete!</h2>

              <p className="text-xl text-slate-600 mb-8">

                You spelled {score.correct} out of {score.total} words correctly.

              </p>

              <button onClick={resetSession} className="bg-blue-600 text-white px-10 py-4 rounded-2xl font-black text-xl hover:bg-blue-700 shadow-xl transition-transform hover:scale-105">

                Practice More

              </button>

            </div>

          )}

        </div>



        {/* History Log */}

        {sessionHistory.length > 0 && (

          <div className="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">

            <h3 className="text-lg font-bold text-slate-800 mb-4 flex items-center gap-2">

              <History className="w-5 h-5 text-slate-400" />

              Recent Practice

            </h3>

            <div className="grid grid-cols-1 gap-2">

              {sessionHistory.slice(0, 10).map((entry, idx) => (

                <div key={idx} className="flex items-center justify-between p-3 bg-slate-50 rounded-xl border border-slate-100">

                  <span className="font-bold text-slate-800 uppercase tracking-widest">{entry.word}</span>

                  <div className="flex items-center gap-3">

                    {!entry.correct && <span className="text-xs font-bold text-red-400 line-through uppercase">{entry.input}</span>}

                    {entry.correct ? <CheckCircle2 className="w-5 h-5 text-green-500" /> : <XCircle className="w-5 h-5 text-red-500" />}

                  </div>

                </div>

              ))}

            </div>

          </div>

        )}

      </div>

    </div>

  );

};



export default App;
