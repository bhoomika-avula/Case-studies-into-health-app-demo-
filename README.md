# Case-studies-into-health-app-demo-
import { createFileRoute, Link } from "@tanstack/react-router";
import { CASES } from "@/lib/cases";
import { PhoneApp } from "@/components/app/PhoneApp";

export const Route = createFileRoute("/")({
  validateSearch: (search: Record<string, unknown>): { case?: string } =>
    typeof search["case"] === "string" ? { case: search["case"] } : {},
  head: () => ({
    meta: [
      { title: "Potential OS — Case study app prototype" },
      { name: "description", content: "Six longevity case studies visualised as health-app insights and suggestions." },
      { property: "og:title", content: "Potential OS — Case study app prototype" },
      { property: "og:description", content: "Six longevity case studies visualised as health-app insights and suggestions." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

function Index() {
  const { case: caseId } = Route.useSearch();
  const c = CASES.find((x) => x.id === caseId) ?? CASES[0]!;

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <header className="mb-8">
        <p className="text-xs uppercase tracking-[0.2em] text-primary">Secvisio GmbH × Hochschule Fresenius · WS 2026/27</p>
        <h1 className="mt-2 font-display text-5xl md:text-6xl">Potential OS — from evidence to everyday tips</h1>
        <p className="mt-3 max-w-3xl text-muted-foreground">
          How the data from our six case studies would appear inside a longevity app, and the suggestions it would give a user. Tap through the phone: Today, Insight and Progress.
        </p>
      </header>

      <nav className="mb-8 flex flex-wrap gap-2">
        {CASES.map((x) => (
          <Link key={x.id} to="/" search={{ case: x.id }} className={`rounded-full border px-4 py-2 text-sm transition ${x.id === c.id ? "border-primary bg-primary text-primary-foreground" : "border-border bg-card hover:bg-muted"}`}>
            {x.n} · {x.short}
          </Link>
        ))}
      </nav>

      <PhoneApp key={c.id} c={c} />
    </main>
  );
}

