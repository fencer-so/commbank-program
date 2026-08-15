import React, { useState } from 'react';
import { useDispatch } from 'react-redux';
import 'emoji-mart/css/emoji-mart.css';
import { Picker } from 'emoji-mart';
import { Goal } from '../../types/Goal'; // adjust relative import if needed
import { addGoal, updateGoal } from '../../store/goalsSlice'; // adjust relative import if needed
import './GoalManager.css';

interface GoalManagerProps {
  goal?: Goal;
  onClose: () => void;
}

export const GoalManager: React.FC<GoalManagerProps> = ({ goal, onClose }) => {
  const dispatch = useDispatch();

  const [title, setTitle] = useState<string>(goal?.title || '');
  const [targetAmount, setTargetAmount] = useState<number | string>(
    goal?.targetAmount || ''
  );
  const [currentAmount, setCurrentAmount] = useState<number | string>(
    goal?.currentAmount || 0
  );
  const [icon, setIcon] = useState<string>(goal?.icon || '🎯');
  const [showEmojiPicker, setShowEmojiPicker] = useState<boolean>(false);

  const handleSelectEmoji = (emoji: any) => {
    setIcon(emoji.native);
    setShowEmojiPicker(false);
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();

    const goalData: Goal = {
      id: goal ? goal.id : Date.now().toString(),
      title,
      targetAmount: Number(targetAmount),
      currentAmount: Number(currentAmount),
      icon: icon || '🎯',
    };

    if (goal) {
      dispatch(updateGoal(goalData));
    } else {
      dispatch(addGoal(goalData));
    }

    onClose();
  };

  return (
    <div className="goal-manager-modal">
      <div className="goal-manager-content">
        <h2>{goal ? 'Edit Goal' : 'Add New Goal'}</h2>
        <form onSubmit={handleSubmit}>
          <div className="form-group icon-group">
            <label>Icon</label>
            <div className="icon-picker-wrapper">
              <button
                type="button"
                className="icon-preview-btn"
                onClick={() => setShowEmojiPicker((prev) => !prev)}
              >
                <span className="goal-icon-display">{icon || '➕'}</span>
                <span className="icon-change-text">Change Icon</span>
              </button>

              {showEmojiPicker && (
                <div className="emoji-picker-container">
                  <Picker
                    onSelect={handleSelectEmoji}
                    title="Pick your icon"
                    emoji="point_up"
                  />
                </div>
              )}
            </div>
          </div>

          <div className="form-group">
            <label htmlFor="title">Goal Title</label>
            <input
              id="title"
              type="text"
              required
              value={title}
              onChange={(e) => setTitle(e.target.value)}
              placeholder="e.g., House Deposit, Holiday Trip"
            />
          </div>

          <div className="form-group">
            <label htmlFor="targetAmount">Target Amount ($)</label>
            <input
              id="targetAmount"
              type="number"
              required
              min="1"
              value={targetAmount}
              onChange={(e) => setTargetAmount(e.target.value)}
              placeholder="e.g., 5000"
            />
          </div>

          <div className="form-group">
            <label htmlFor="currentAmount">Current Saved Amount ($)</label>
            <input
              id="currentAmount"
              type="number"
              min="0"
              value={currentAmount}
              onChange={(e) => setCurrentAmount(e.target.value)}
              placeholder="e.g., 1000"
            />
          </div>

          <div className="form-actions">
            <button type="button" className="btn-secondary" onClick={onClose}>
              Cancel
            </button>
            <button type="submit" className="btn-primary">
              {goal ? 'Save Changes' : 'Create Goal'}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
};

export default GoalManager;
