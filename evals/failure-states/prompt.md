---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Review this React component for an invoicing dashboard:

function RevenueCard() {
  const { data } = useQuery(revenueQuery);
  const total = (data?.invoices ?? []).reduce((sum, i) => sum + i.amount, 0);
  return <div><h2>This month</h2><p>${total}</p></div>;
}
