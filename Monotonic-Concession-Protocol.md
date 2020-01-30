# Monotonic Concession Protocol

The Monotonic Concession Protocol (MCP) is a multilateral negotiation protocol that was proposed in (Endriss, 2006) for multi-agent negotiation, and it is characterized by mimiquing, in a simplified way, the negotiation process carried out by humans when they try to reach consensus when making a decision about a topic. During negotiation, the agents engage in rounds, each agent making proposals of items that need to be assessed by the other agents, until an agreement is reached or the negotiation finishes with a conflict. The agents abide by a set of predefined rules that specify the range of “legal” moves available at each agent at any stage of the negotiation process. In MCP, these rules have are related to: (i) the agreement criterion, (ii) which agent makes the next concession (after a round with no agreement), and (iii) how much an agent should concede. The protocol makes the following assumptions: (i) an agent cannot influence the negotiation position of other agents (e.g., by exchanging a justification), and (ii) an agent has to assign quantitative utilities to proposals (often, via a utility function).

The steps of the MCP protocol are summarized below.

1. Each agent makes an initial proposal (item) according to its own Initial Proposal strategy
1. Check for agreement on all agents (about the item) considering the Agreement Criterion
1. If there is a deal, then the proposal is returned and the negotiation ends with a Success
1. Else, if there is a conflict, determine which agents must concede according to the Concession decision rule (Zeuthen, product increasing, etc.)
1. If no agent can concede, the the negotiation ends with a Conflict
1. Else, If somebody can concede, an agent makes a concession proposing a different item according to the Concession strategies (Nash, Utilitarian, Desires Distance, etc.) and go to step 2.

At the beginning (step 1), each agent makes an initial proposal according to its Initial Proposal strategy. For example, an agent might propose its “favorite” or top-ranked item if its Initial Proposal strategy is the Egocentric one, i.e. always select the proposal with the highest utility value for the agent. Then, the initial proposals made all the agents are exchanged in order to determine if an agreement over one of those proposals can be reached. The notion of agreement or deal is defined in terms of the utility of a given proposal for the agents. Thus, there is an agreement if one agent makes a proposal that is at least as good for any other agent as their own current proposals.

If a deal is reached, the proposal that satisfies all the agents is chosen. If various proposals meet this criterion, we pick one of them randomly. However, if no agreement can be reached, one (or more) of the agents must concede. A concession means that an agent looks for an inferior proposal in terms of its own utility, with the hope of reaching an agreement. Which agent should make a concession is determined by the concession decision rule and which proposal (out of all the candidate proposals of the conceding agent) should be proposed is determined by the concession strategy. If none of the agents can concede, the process finishes with no-agreement (the conflict deal is returned).

![MCP](https://github.com/sschia/magres/blob/master/mcp.jpg)