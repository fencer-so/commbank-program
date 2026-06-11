import axios from "axios";
import { Goal } from "./types"; // adjust path if needed

export async function updateGoal(
  goalId: string,
  updatedGoal: Goal
): Promise<boolean> {
  try {
    await axios.put(
      `${API_ROOT}/api/Goal/${goalId}`,
      updatedGoal
    );

    return true;
  } catch (error: any) {
    console.error("Failed to update goal:", error);
    return false;
  }
}
