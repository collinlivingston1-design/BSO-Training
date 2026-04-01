"use client";

import { useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Award,
  AlertTriangle,
  BookOpen,
  CalendarDays,
  Camera,
  Car,
  CheckCircle2,
  ChevronRight,
  ClipboardCheck,
  ClipboardList,
  LifeBuoy,
  Lock,
  Mail,
  MapPin,
  Radio,
  Scale,
  Shield,
  User,
  Waves,
} from "lucide-react";

const brand = {
  primary: "#0f4c81",
  secondary: "#1f6aa5",
  sea: "#2d6f73",
};

const modules = [
  {
    id: "welcome",
    title: "Welcome and Responsibilities",
    duration: "10 min",
    completed: true,
    lessons: [
      "Mission, values, and service mindset",
      "BSO responsibilities on beach and street",
      "When to assist police, fire, rescue, and EMS",
    ],
  },
  {
    id: "operations",
    title: "Scheduling, Email, and Uniforms",
    duration: "12 min",
    completed: true,
    lessons: [
      "Time-off procedures and holiday staffing",
      "Outlook email expectations",
      "Uniform, appearance, undershirts, and footwear",
    ],
  },
  {
    id: "equipment",
    title: "Radios, Vehicles, and Body Cameras",
    duration: "18 min",
    completed: false,
    lessons: [
      "Radio pickup and readiness",
      "Vehicle fueling, speeds, and cleaning standards",
      "Body camera activation, docking, and upload",
    ],
  },
  {
    id: "enforcement",
    title: "Ordinances, Citations, and Court",
    duration: "20 min",
    completed: false,
    lessons: [
      "Common beach violations and fine ranges",
      "Official summons and parking citations",
      "Ticket systems and testimony readiness",
    ],
  },
  {
    id: "emergency",
    title: "Emergency Support Scenarios",
    duration: "15 min",
    completed: false,
    lessons: [
      "Missing person information gathering",
      "Water rescue support priorities",
      "Crowd control and scene support basics",
    ],
  },
];

const responsibilities = [
  "Enforce town ordinances on the street and beach, including dog, alcohol, and parking violations.",
  "Appear in municipal court when needed, generally during the first two Tuesdays of each month.",
  "Assist police, fire, rescue, and EMS with incidents such as crowd control, traffic direction, searches, and emergency scenes.",
  "Respond to animal control calls unless disease-related conditions require escalation.",
  "Request police or fire/rescue support when a situation exceeds BSO scope.",
  "Maintain issued equipment including radios, uniforms, vehicles, and body-worn cameras.",
];

const quickStandards = [
  {
    title: "Scheduling",
    icon: CalendarDays,
    points: [
      "Submit time-off and vacation requests to the BSO Coordinator at least two weeks before the start of the month requested.",
      "For short-notice time off, contact the shift supervisor directly.",
      "Holidays are all-hands-on-deck operations.",
    ],
  },
  {
    title: "Email",
    icon: Mail,
    points: [
      "Use issued Outlook email as your primary professional communication channel.",
      "Monitor messages from inside and outside the department regularly.",
      "Treat email as an operational tool, not an optional inbox.",
    ],
  },
  {
    title: "Uniform",
    icon: Shield,
    points: [
      "Department provides khaki shirt, navy shorts, navy pants, and belt.",
      "Officer supplies undershirts, socks, and black shoes.",
      "Uniforms should be clean, professional, and not wrinkled.",
    ],
  },
];

const equipment = [
  {
    title: "Radios",
    icon: Radio,
    details: [
      "A radio is required for every BSO during duty.",
      "Radios are not assigned individually and are picked up from the squad room.",
      "Stay radio-aware at all times, especially during missing person and rescue calls.",
    ],
  },
  {
    title: "Vehicles",
    icon: Car,
    details: [
      "Fleet includes marked Kubotas and unmarked rental Polaris vehicles.",
      "Wear safety restraints while operating vehicles, except when authorized on the beach.",
      "Refuel at half tank or below using department-issued gas cards. Beach carts are diesel only.",
      "Clean vehicles after use and report any mechanical problems immediately.",
      "Residential speeds do not exceed 25 mph; beach operation is generally 8–10 mph unless emergency conditions require otherwise.",
      "Use 4-wheel drive and low gear before entering the beach.",
    ],
  },
  {
    title: "Body Cameras",
    icon: Camera,
    details: [
      "Body-worn cameras are to be worn throughout the shift.",
      "Activate before citizen interactions involving violations or advice.",
      "The main front button starts recording, and the device buffers 30 seconds before activation.",
      "Dock the assigned camera after shift and verify upload.",
      "Recorded evidence must be classified properly for court use.",
    ],
  },
];

const enforcement = [
  {
    title: "Beach Ordinances",
    icon: Scale,
    items: [
      "Common violations include alcohol, dog-related offenses, and restricted swimming area violations.",
      "Typical cited fine ranges for common beach violations are listed as $260–$1040.",
      "Officers should know the ordinance source material and cite accurately.",
    ],
  },
  {
    title: "Official Summons",
    icon: ClipboardList,
    items: [
      "Use the official summons citation book for appropriate ordinance violations.",
      "Complete details thoroughly and legibly.",
      "Enter official summons tickets at the end of shift.",
    ],
  },
  {
    title: "Parking Citations",
    icon: MapPin,
    items: [
      "Common violations include blocking access paths, hydrants, driveways, yellow curbs, handicap spaces, and tire-on-pavement violations.",
      "Many standard parking fines are $50, with some higher penalties such as hydrant and handicap-related violations.",
      "Parking citations should be entered through the designated system.",
    ],
  },
];

const emergencyScenarios = [
  {
    title: "Missing Person Response",
    description: "Gather the right information quickly and transmit it clearly to dispatch.",
    checklist: [
      "Name",
      "Age",
      "Race",
      "Gender",
      "Last known location",
      "Stature",
      "Clothing description",
      "Relevant medical issues or ailments",
      "Notify dispatch once located and reunited",
    ],
  },
  {
    title: "Water Rescue Support",
    description: "Time matters. Notify dispatch immediately and support fire/rescue or police direction on scene.",
    checklist: [
      "Call it in fast",
      "Get exact location",
      "Support responding personnel",
      "Manage bystanders if directed",
      "Do not freelance beyond assignment",
    ],
  },
  {
    title: "General Incident Support",
    description: "BSOs may be used for crowd control, traffic direction, search support, and scene organization.",
    checklist: [
      "Listen for assignments",
      "Use radio discipline",
      "Document key information",
      "Stay visible and professional",
      "Request backup when needed",
    ],
  },
];

const quizQuestions = [
  {
    question: "When should a Beach Service Officer activate a body camera?",
    options: [
      "Only when making an arrest",
      "Any time they intend to interact with a citizen regarding a violation or to give advice",
      "Only when a supervisor requests it",
      "Only when inside a vehicle",
    ],
    answer: 1,
  },
  {
    question: "What should a BSO do if a fleet vehicle drops to half a tank or below?",
    options: [
      "Ignore it until the next shift",
      "Refuel with a department-issued gas card",
      "Park the vehicle and leave a note",
      "Use personal funds for fuel",
    ],
    answer: 1,
  },
  {
    question: "Which system is used to enter parking citations?",
    options: ["Axon", "Outlook", "T2", "LawTrak only"],
    answer: 2,
  },
  {
    question: "Which information is essential in a missing person call?",
    options: [
      "Only the person’s first name",
      "Name, age, race, gender, last known location, stature, clothing, and ailments",
      "Vehicle registration only",
      "Social media profile",
    ],
    answer: 1,
  },
];

function cn(...classes: string[]) {
  return classes.filter(Boolean).join(" ");
}

function Section({ title, subtitle, children }: { title: string; subtitle?: string; children: React.ReactNode }) {
  return (
    <section className="mx-auto max-w-7xl px-6 py-16 lg:px-8">
      <div className="mb-8 max-w-2xl">
        <h2 className="text-3xl font-semibold tracking-tight">{title}</h2>
        {subtitle ? <p className="mt-3 text-slate-400">{subtitle}</p> : null}
      </div>
      {children}
    </section>
  );
}

function Card({ className = "", children }: { className?: string; children: React.ReactNode }) {
  return <div className={cn("rounded-3xl border border-white/10 bg-slate-900 text-white", className)}>{children}</div>;
}

function BadgePill({ children, className = "", style }: { children: React.ReactNode; className?: string; style?: React.CSSProperties }) {
  return <span className={cn("inline-flex rounded-full px-4 py-1 text-sm", className)} style={style}>{children}</span>;
}

function LoginPanel() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [loggedIn, setLoggedIn] = useState(false);

  return (
    <Card className="bg-slate-950/70 shadow-2xl">
      <div className="p-6">
        <div className="mb-2 flex items-center gap-3 text-xl font-semibold">
          <div className="rounded-2xl bg-white/5 p-2"><Lock className="h-5 w-5" /></div>
          Officer Login Portal
        </div>
        <p className="mb-5 text-sm text-slate-400">Demo portal for officer access, training progress, and certification tracking.</p>

        {!loggedIn ? (
          <div className="space-y-4">
            <div>
              <label className="mb-2 block text-sm text-slate-300">Department Email</label>
              <input
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="officer@sullivansisland-sc.gov"
                className="w-full rounded-2xl border border-white/10 bg-white/5 px-4 py-3 text-white outline-none placeholder:text-slate-500"
              />
            </div>
            <div>
              <label className="mb-2 block text-sm text-slate-300">Password</label>
              <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Enter password"
                className="w-full rounded-2xl border border-white/10 bg-white/5 px-4 py-3 text-white outline-none placeholder:text-slate-500"
              />
            </div>
            <button
              onClick={() => setLoggedIn(Boolean(email && password))}
              className="w-full rounded-2xl px-4 py-3 font-medium text-white"
              style={{ backgroundColor: brand.primary }}
            >
              Sign In
            </button>
          </div>
        ) : (
          <div className="space-y-4">
            <div className="rounded-2xl border border-emerald-400/20 bg-emerald-400/10 p-4 text-sm text-emerald-100">
              Logged in successfully. This is a front-end demo. A real deployment would connect this form to secure authentication.
            </div>
            <div className="grid gap-3 sm:grid-cols-2">
              <div className="rounded-2xl bg-white/5 p-4">
                <div className="mb-2 flex items-center gap-2 text-slate-200"><User className="h-4 w-4" /> Officer Profile</div>
                <p className="text-sm text-slate-400">Beach Services Officer</p>
              </div>
              <div className="rounded-2xl bg-white/5 p-4">
                <div className="mb-2 flex items-center gap-2 text-slate-200"><Award className="h-4 w-4" /> Certification Status</div>
                <p className="text-sm text-slate-400">In Progress</p>
              </div>
            </div>
          </div>
        )}
      </div>
    </Card>
  );
}

function QuizPanel() {
  const [selected, setSelected] = useState<Record<number, number>>({});
  const [submitted, setSubmitted] = useState(false);

  const score = useMemo(
    () => quizQuestions.reduce((acc, q, index) => acc + (selected[index] === q.answer ? 1 : 0), 0),
    [selected]
  );

  return (
    <Card>
      <div className="p-6">
        <div className="mb-2 flex items-center gap-3 text-2xl font-semibold">
          <ClipboardCheck className="h-5 w-5" /> Knowledge Check
        </div>
        <p className="mb-6 text-sm text-slate-400">Sample training quiz with pass/fail style feedback.</p>

        <div className="space-y-6">
          {quizQuestions.map((q, qIndex) => (
            <div key={q.question} className="rounded-2xl border border-white/10 bg-white/5 p-4">
              <p className="mb-3 font-medium text-slate-100">{qIndex + 1}. {q.question}</p>
              <div className="grid gap-2">
                {q.options.map((option, oIndex) => {
                  const isSelected = selected[qIndex] === oIndex;
                  const isCorrect = q.answer === oIndex;
                  return (
                    <button
                      key={option}
                      onClick={() => setSelected((prev) => ({ ...prev, [qIndex]: oIndex }))}
                      className={cn(
                        "rounded-2xl border px-4 py-3 text-left text-sm transition",
                        isSelected ? "border-cyan-300 bg-cyan-300/10 text-white" : "border-white/10 bg-slate-950/50 text-slate-300 hover:bg-white/5",
                        submitted && isCorrect ? "ring-1 ring-emerald-400" : ""
                      )}
                    >
                      {option}
                    </button>
                  );
                })}
              </div>
            </div>
          ))}
        </div>

        <div className="mt-6 flex flex-wrap gap-3">
          <button onClick={() => setSubmitted(true)} className="rounded-2xl px-4 py-3 font-medium text-white" style={{ backgroundColor: brand.secondary }}>
            Submit Quiz
          </button>
          <button
            className="rounded-2xl border border-white/20 bg-transparent px-4 py-3 text-white"
            onClick={() => {
              setSelected({});
              setSubmitted(false);
            }}
          >
            Reset
          </button>
        </div>

        {submitted && (
          <div className="mt-6 rounded-2xl border border-white/10 bg-slate-950/60 p-5">
            <div className="mb-2 flex items-center justify-between gap-4">
              <p className="font-medium">Score</p>
              <BadgePill className="bg-white/10 text-white">{score} / {quizQuestions.length}</BadgePill>
            </div>
            <div className="h-3 w-full overflow-hidden rounded-full bg-white/10">
              <div className="h-full rounded-full" style={{ width: `${(score / quizQuestions.length) * 100}%`, backgroundColor: brand.secondary }} />
            </div>
            <p className="mt-3 text-sm text-slate-300">
              {score >= 3
                ? "Passing demonstration score. In production, this could save completion to an officer record."
                : "Below sample pass threshold. Review the material and retake the quiz."}
            </p>
          </div>
        )}
      </div>
    </Card>
  );
}

export default function Page() {
  const completedCount = modules.filter((m) => m.completed).length;
  const progressValue = (completedCount / modules.length) * 100;
  const [activeEquipment, setActiveEquipment] = useState("Radios");
  const [openScenario, setOpenScenario] = useState<string | null>(emergencyScenarios[0].title);

  return (
    <main className="min-h-screen bg-slate-950 text-slate-50">
      <section
        className="relative overflow-hidden border-b border-white/10"
        style={{
          background: "radial-gradient(circle at top, rgba(45,111,115,0.24), transparent 35%), linear-gradient(180deg, #07111d 0%, #0b1f33 52%, #0d1726 100%)",
        }}
      >
        <div className="absolute inset-0 opacity-20">
          <div className="absolute -left-24 top-20 h-64 w-64 rounded-full blur-3xl" style={{ backgroundColor: brand.sea }} />
          <div className="absolute right-0 top-0 h-72 w-72 rounded-full blur-3xl" style={{ backgroundColor: brand.primary }} />
        </div>

        <div className="relative mx-auto max-w-7xl px-6 py-8 lg:px-8">
          <div className="mb-6 flex flex-wrap items-center justify-between gap-4 rounded-3xl border border-white/10 bg-white/5 px-5 py-4 backdrop-blur">
            <div className="flex items-center gap-3">
              <div className="flex h-12 w-12 items-center justify-center rounded-2xl text-white" style={{ backgroundColor: brand.primary }}>
                <Shield className="h-6 w-6" />
              </div>
              <div>
                <p className="text-sm uppercase tracking-[0.2em] text-slate-400">Training Portal</p>
                <p className="font-semibold text-white">Sullivan’s Island Beach Services</p>
              </div>
            </div>
            <div className="flex flex-wrap gap-2">
              <BadgePill className="border border-white/15 bg-white/10 text-slate-100">Onboarding</BadgePill>
              <BadgePill className="border border-white/15 bg-white/10 text-slate-100">Quizzes</BadgePill>
              <BadgePill className="border border-white/15 bg-white/10 text-slate-100">Certification Tracking</BadgePill>
            </div>
          </div>

          <div className="grid gap-8 lg:grid-cols-[1.15fr,0.85fr] lg:items-start">
            <div>
              <div className="mb-4 flex flex-wrap items-center gap-3">
                <BadgePill className="text-white" style={{ backgroundColor: brand.primary }}>Sullivan’s Island</BadgePill>
                <BadgePill className="bg-white/10 text-slate-100">Beach Services Officer Training Website</BadgePill>
              </div>

              <motion.h1
                initial={{ opacity: 0, y: 12 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.5 }}
                className="max-w-4xl text-4xl font-semibold tracking-tight sm:text-5xl lg:text-6xl"
              >
                Branded onboarding, login, quizzes, and certification tracking for Beach Services Officers
              </motion.h1>

              <p className="mt-6 max-w-3xl text-base leading-7 text-slate-300 sm:text-lg">
                This training portal includes branded styling, a demo officer login, learning modules, quiz functionality,
                and certification tracking based on the Beach Service Officer onboarding material.
              </p>

              <div className="mt-8 flex flex-wrap gap-3">
                <button className="rounded-2xl px-4 py-3 font-medium text-white" style={{ backgroundColor: brand.primary }}>
                  Enter Training Portal
                </button>
                <button className="rounded-2xl border border-white/30 bg-transparent px-4 py-3 text-white">
                  Review Modules
                </button>
              </div>
            </div>

            <LoginPanel />
          </div>

          <div className="mt-10 grid gap-4 sm:grid-cols-2 xl:grid-cols-4">
            {[
              [String(modules.length), "Training modules"],
              ["Quiz", "Knowledge checks built in"],
              ["Portal", "Demo login experience"],
              ["Track", "Certification progress view"],
            ].map(([value, label]) => (
              <Card key={label} className="bg-white/5 shadow-2xl shadow-black/20">
                <div className="p-6">
                  <p className="text-3xl font-semibold">{value}</p>
                  <p className="mt-2 text-sm text-slate-300">{label}</p>
                </div>
              </Card>
            ))}
          </div>
        </div>
      </section>

      <Section title="Mission and Operating Mindset">
        <div className="grid gap-8 lg:grid-cols-[1.05fr,0.95fr]">
          <Card className="bg-slate-900/70">
            <div className="p-6">
              <h3 className="text-2xl font-semibold">Department Values</h3>
              <p className="mt-4 text-slate-300">
                Sullivan’s Island Beach Services Officers support a policing mission centered on professional, transparent,
                and ethical service while helping keep the island safe for residents, businesses, and visitors.
              </p>
              <div className="mt-5 grid gap-3 sm:grid-cols-2">
                {["Professionalism", "Respect", "Integrity", "Dedication", "Excellence"].map((value) => (
                  <div key={value} className="rounded-2xl border border-white/10 bg-white/5 p-4">
                    <div className="flex items-center gap-2">
                      <CheckCircle2 className="h-4 w-4" />
                      <span className="font-medium text-slate-100">{value}</span>
                    </div>
                  </div>
                ))}
              </div>
            </div>
          </Card>

          <Card>
            <div className="p-6">
              <div className="mb-2 flex items-center gap-3 text-2xl font-semibold">
                <Award className="h-5 w-5" /> Certification Progress
              </div>
              <p className="text-sm text-slate-400">Example officer training dashboard.</p>

              <div className="mt-5 rounded-2xl border border-white/10 bg-white/5 p-4">
                <div className="mb-2 flex items-center justify-between gap-4">
                  <p className="font-medium">Overall completion</p>
                  <BadgePill className="bg-white/10 text-white">{completedCount}/{modules.length} modules</BadgePill>
                </div>
                <div className="h-3 w-full overflow-hidden rounded-full bg-white/10">
                  <div className="h-full rounded-full" style={{ width: `${progressValue}%`, backgroundColor: brand.secondary }} />
                </div>
                <p className="mt-3 text-sm text-slate-300">Track onboarding completion before field release or seasonal refresh.</p>
              </div>

              <div className="mt-4 space-y-3">
                {modules.map((module) => (
                  <div key={module.id} className="flex items-center justify-between rounded-2xl border border-white/10 bg-slate-950/60 p-4">
                    <div>
                      <p className="font-medium text-slate-100">{module.title}</p>
                      <p className="text-sm text-slate-400">{module.duration}</p>
                    </div>
                    <BadgePill className={module.completed ? "bg-emerald-500/20 text-emerald-200" : "bg-amber-500/20 text-amber-200"}>
                      {module.completed ? "Completed" : "In Progress"}
                    </BadgePill>
                  </div>
                ))}
              </div>
            </div>
          </Card>
        </div>
      </Section>

      <Section title="Training Modules" subtitle="Structured onboarding sections officers can move through in sequence.">
        <div className="grid gap-4 lg:grid-cols-2">
          {modules.map((module, index) => (
            <motion.div
              key={module.id}
              initial={{ opacity: 0, y: 10 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: index * 0.04 }}
            >
              <Card>
                <div className="p-6">
                  <div className="flex items-center justify-between gap-4 text-xl font-semibold">
                    <span>{module.title}</span>
                    <BadgePill className="bg-white/10 text-white">{module.duration}</BadgePill>
                  </div>
                  <div className="mt-4 space-y-3 text-sm leading-6 text-slate-300">
                    {module.lessons.map((lesson) => (
                      <div key={lesson} className="flex items-start gap-3 rounded-2xl border border-white/10 bg-white/5 p-3">
                        <BookOpen className="mt-1 h-4 w-4 shrink-0 text-cyan-300" />
                        <span>{lesson}</span>
                      </div>
                    ))}
                  </div>
                  <button className="mt-4 rounded-2xl border border-white/20 bg-transparent px-4 py-3 text-white">
                    Open Module <ChevronRight className="ml-2 inline h-4 w-4" />
                  </button>
                </div>
              </Card>
            </motion.div>
          ))}
        </div>
      </Section>

      <Section title="Core Responsibilities" subtitle="Field expectations for Beach Services Officers.">
        <div className="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
          {responsibilities.map((item, index) => (
            <Card key={item} className="bg-slate-950">
              <div className="flex h-full gap-4 p-6">
                <div className="flex h-10 w-10 shrink-0 items-center justify-center rounded-2xl bg-cyan-400/10 text-cyan-200">
                  <span className="text-sm font-semibold">{index + 1}</span>
                </div>
                <p className="leading-7 text-slate-300">{item}</p>
              </div>
            </Card>
          ))}
        </div>
      </Section>

      <Section title="Daily Standards" subtitle="Baseline expectations for scheduling, communication, and presentation.">
        <div className="grid gap-6 lg:grid-cols-3">
          {quickStandards.map((section) => {
            const Icon = section.icon;
            return (
              <Card key={section.title}>
                <div className="p-6">
                  <div className="flex items-center gap-3 text-xl font-semibold">
                    <div className="rounded-2xl bg-white/5 p-2"><Icon className="h-5 w-5" /></div>
                    {section.title}
                  </div>
                  <ul className="mt-4 space-y-3 text-sm leading-6 text-slate-300">
                    {section.points.map((point) => (
                      <li key={point} className="flex gap-3">
                        <CheckCircle2 className="mt-1 h-4 w-4 shrink-0 text-cyan-300" />
                        <span>{point}</span>
                      </li>
                    ))}
                  </ul>
                </div>
              </Card>
            );
          })}
        </div>
      </Section>

      <Section title="Equipment and Readiness" subtitle="Review essential field tools and the standards tied to their use.">
        <div className="mb-6 flex flex-wrap gap-2 rounded-2xl bg-slate-900 p-2">
          {equipment.map((item) => (
            <button
              key={item.title}
              onClick={() => setActiveEquipment(item.title)}
              className={cn(
                "rounded-xl px-4 py-2 text-sm",
                activeEquipment === item.title ? "bg-white text-slate-900" : "bg-transparent text-white"
              )}
            >
              {item.title}
            </button>
          ))}
        </div>

        {equipment.filter((item) => item.title === activeEquipment).map((item) => {
          const Icon = item.icon;
          return (
            <Card key={item.title}>
              <div className="p-6">
                <div className="flex items-center gap-3 text-2xl font-semibold">
                  <div className="rounded-2xl bg-cyan-400/10 p-2 text-cyan-200"><Icon className="h-5 w-5" /></div>
                  {item.title}
                </div>
                <div className="mt-4 grid gap-4 md:grid-cols-2">
                  {item.details.map((detail) => (
                    <div key={detail} className="rounded-2xl border border-white/10 bg-white/5 p-4 text-sm leading-6 text-slate-300">
                      {detail}
                    </div>
                  ))}
                </div>
              </div>
            </Card>
          );
        })}
      </Section>

      <Section title="Enforcement and Documentation" subtitle="Enforcement is only as strong as accuracy, consistency, and documentation.">
        <div className="grid gap-6 lg:grid-cols-3">
          {enforcement.map((section) => {
            const Icon = section.icon;
            return (
              <Card key={section.title}>
                <div className="p-6">
                  <div className="flex items-center gap-3 text-xl font-semibold">
                    <div className="rounded-2xl bg-white/5 p-2"><Icon className="h-5 w-5" /></div>
                    {section.title}
                  </div>
                  <ul className="mt-4 space-y-3 text-sm leading-6 text-slate-300">
                    {section.items.map((item) => (
                      <li key={item} className="flex gap-3">
                        <CheckCircle2 className="mt-1 h-4 w-4 shrink-0 text-cyan-300" />
                        <span>{item}</span>
                      </li>
                    ))}
                  </ul>
                </div>
              </Card>
            );
          })}
        </div>
      </Section>

      <Section title="Knowledge Check">
        <QuizPanel />
      </Section>

      <Section title="Emergency Support Playbooks" subtitle="Quick-reference guides for likely support scenarios.">
        <div className="space-y-4">
          {emergencyScenarios.map((scenario) => (
            <Card key={scenario.title}>
              <button
                onClick={() => setOpenScenario(openScenario === scenario.title ? null : scenario.title)}
                className="flex w-full items-center justify-between px-6 py-5 text-left text-lg font-medium"
              >
                <span>{scenario.title}</span>
                <ChevronRight className={cn("h-5 w-5 transition", openScenario === scenario.title ? "rotate-90" : "")} />
              </button>
              {openScenario === scenario.title ? (
                <div className="px-6 pb-6">
                  <p className="mb-4 text-sm leading-6 text-slate-300">{scenario.description}</p>
                  <div className="grid gap-3 md:grid-cols-2 xl:grid-cols-3">
                    {scenario.checklist.map((item) => (
                      <div key={item} className="rounded-2xl border border-white/10 bg-white/5 p-4 text-sm text-slate-200">
                        {item}
                      </div>
                    ))}
                  </div>
                </div>
              ) : null}
            </Card>
          ))}
        </div>
      </Section>

      <section className="mx-auto max-w-7xl px-6 pb-20 lg:px-8">
        <div className="rounded-[2rem] border border-amber-400/20 bg-amber-400/10 p-6 text-white">
          <div className="mb-2 flex items-center gap-3 text-lg font-semibold">
            <AlertTriangle className="h-5 w-5" />
            What this version includes
          </div>
          <p className="text-slate-200">
            Branded visual design, a demo login experience, structured modules, sample quiz logic, and certification-progress panels.
            To make it production-ready, connect login to a real authentication provider, store progress in a database, and add official logos if you have the image files and permission to use them.
          </p>
        </div>
      </section>
    </main>
  );
}
